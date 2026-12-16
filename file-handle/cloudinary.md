# Cloudinary File Upload Utility

Copy everything below the line and paste it to any AI (ChatGPT, Claude, Codex, Copilot, etc.) whenever you want to understand, reuse, or modify this utility.
The reference code it talks about is in the [Reference code](#reference-code) section at the bottom.

---

You are a senior Node.js backend engineer. I am reusing an existing, working file-upload utility in a new project. Treat the reference code below as the source of truth: it configures Cloudinary from environment variables, uploads a locally stored file with `resource_type: "auto"`, deletes the temporary local file after a successful upload, cleans up on failure, and returns Cloudinary's response object.

When I ask about this code, or want to reuse it in another project:

1. Explain its purpose in simple, beginner-friendly language before touching any code.
2. Walk through the important syntax and concepts line by line (`cloudinary.config`, `process.env`, `async/await`, `uploader.upload`, `resource_type: "auto"`, `fs.unlinkSync`, `try/catch`, `export`).
3. Explain why this approach is used instead of the alternatives (why environment variables, why upload first and delete after, why return the full response instead of just a URL).
4. Show how another file imports and calls the utility, including the typical Multer flow: Multer saves the upload to a temp path, my route calls the utility with `req.file.path`, and the returned `secure_url` is stored in my database.
5. Identify production issues and security concerns, such as:
   - `fs.unlinkSync` blocking the event loop;
   - cleanup errors masking the real upload result;
   - returning `null` on failure with no logging or error details;
   - orphaned Cloudinary assets when a database write fails after upload, or when a file is replaced but the old asset is never deleted;
   - trusting `file.path` / `file.mimetype` from the client without validation;
   - missing startup validation for the three required environment variables.
6. Suggest improvements that follow modern Node.js best practices, for example `fs.promises.unlink` with its own try/catch, a custom `ApiError` instead of silent `null`, an optional `folder` argument, and deleting the old Cloudinary asset by `public_id` on replace.
7. Preserve the original behaviour when modifying it: upload, return the response, remove the local temp file, never throw for an upload failure unless I ask for that change.
8. Add comments wherever a new or advanced concept is introduced.
9. Do not rewrite the entire implementation unnecessarily. Explain each change and the reason for it before showing the new code.
10. Keep explanations simple, practical, and suitable for someone learning Node.js backend development.

Output format: brief explanation, then the concept-by-concept breakdown, then the usage example, then (only if relevant) the improved version with a short diff-style summary of what changed and why.

Forbidden shortcuts: hardcoding credentials in source code; returning the local file path to the client as if it were a permanent URL; keeping the temp file when the upload fails; deleting the local file before the upload resolves.

---

## Reference code

```js
import { v2 as cloudinary } from "cloudinary";
import fs from "fs";

// 1. Configure Cloudinary once, at module load, using environment variables.
//    Never hardcode cloud_name / api_key / api_secret in source code.
//    All three values come from your .env file (or the hosting provider's env settings).
cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

// 2. Reusable async function: takes the path of a file that is already on local disk
//    (usually written there by Multer) and uploads it to Cloudinary.
//    Returns the Cloudinary response object on success, or null on failure.
const uploadOnCloudinary = async (localFilePath) => {
  try {
    // Guard clause: nothing to upload -> return early instead of throwing.
    if (!localFilePath) return null;

    // 3. cloudinary.uploader.upload() sends the file over HTTPS.
    //    It is awaited because it returns a Promise.
    //    resource_type: "auto" lets Cloudinary detect image / video / raw file itself,
    //    so this one helper works for every upload type.
    const response = await cloudinary.uploader.upload(localFilePath, {
      resource_type: "auto",
    });

    // 4. Upload succeeded. The local copy is now redundant, so delete it.
    //    response contains useful fields: secure_url, url, public_id, format,
    //    bytes, resource_type, etc. Store public_id in your DB so you can
    //    delete or transform the asset later.
    fs.unlinkSync(localFilePath);

    // Return the full Cloudinary response so callers can pick what they need.
    return response;
  } catch (error) {
    // 5. Upload failed (bad credentials, network error, unsupported file, quota...).
    //    Still remove the temp file so failed uploads do not fill the server disk.
    //    existsSync() prevents unlinkSync() from throwing if the file is already gone.
    if (localFilePath && fs.existsSync(localFilePath)) {
      fs.unlinkSync(localFilePath);
    }

    // 6. Swallowing the error here keeps the caller simple: it only has to check
    //    for null. Note: no details reach your logs this way - see Production notes.
    return null;
  }
};

// 7. Named export so any module can import only this helper.
export { uploadOnCloudinary };
```

## Usage

Multer writes the incoming file to disk, then the route passes that temporary path to the utility:

```js
import { uploadOnCloudinary } from "../utils/cloudinary.js";

// req.file is provided by Multer (upload.single("avatar"))
const uploaded = await uploadOnCloudinary(req.file?.path);
if (!uploaded) {
  // upload failed and the temp file was already cleaned up
  throw new ApiError(500, "File upload failed");
}

const avatarUrl = uploaded.secure_url;
const avatarPublicId = uploaded.public_id; // save this for future deletes
```

## Environment variables

```env
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

## Production notes

- `fs.unlinkSync` blocks the event loop; prefer `await fs.promises.unlink()` wrapped in its own `try/catch` so a cleanup error cannot hide the upload result.
- Returning `null` loses the failure reason. Log `error` (never the credentials) or throw a typed error from the caller's perspective.
- If the database write fails after a successful upload, delete the Cloudinary asset by `public_id`; otherwise the file is orphaned in the cloud.
- When replacing a file, remove the previous `public_id` from Cloudinary, not just the new local temp file.
- Validate the file type and size in Multer (`limits`, `fileFilter`) before this helper is called.

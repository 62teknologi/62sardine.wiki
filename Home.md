# What is 62sardine

62sardine is a robust file management system designed to empower developers with versatile tools for both file management and data export.

## Features:

1. Image Manipulation:

    * Resize Image: Users can dynamically resize images by specifying width and height parameters.
    * Compress Image: Efficiently compress images with varying quality options.

2. Temporary URLs:

    * Generate temporary URLs for files, ensuring secure access for a specified duration.

3. File Operations:

    * Find All: Retrieve a list of files in a specified path.
    * Upload: Seamlessly upload files with options for resizing and compression.
    * Delete: Remove files based on specified paths.

4. Export to Multiple Formats:

    * CSV: Generate CSV files with specified headings and data.
    * XLSX: Create Excel files with customizable sheets, headings, and data.
    * PDF: Export data to PDF with the ability to customize templates.
5. Template-Based PDF Generation:

    * Utilize HTML templates for PDF generation, providing flexibility in designing output.
    * Customize PDF options such as compression, grayscale, and quality.

6. Error Handling:

    * Robust error handling ensures a smooth user experience.

### **Additional Information:**
* Handle data export to CSV, XLSX, and PDF formats.
* Customizable PDF generation with template support.
* Manage images with options for resizing and compression.
* Generate temporary URLs for secure file access.

**_Perform standard file operations such as finding, uploading, and deleting._**
**_62sardine is a valuable asset for developers, offering a comprehensive set of tools for efficient file management and data export in various applications._**

## Installation

1. **clone this repo**
```
git clone https://github.com/62teknologi/62sardine.git
```

2. **Init submodule**
```
git submodule update --init --recursive
```

3. **Update submodule**
```
git submodule update --recursive --remote
```

4. **Build Binary**
```
go build main.go
```

5. **Move the binary files to the microservice/sardine/bin/ Folder**

6. **add `.env` file to /bin**

**Example .env**

```
HTTP_SERVER_ADDRESS="0.0.0.0:10082"
FILESYSTEM_DISK="local|s3|do|gcs|oss"
FILESYSTEM_FOLDER=sardine-services
APP_URL=http://localhost:8000

AWS_ACCESS_KEY_ID=AWS_ACCESS_KEY_ID
AWS_ACCESS_KEY_SECRET=AWS_ACCESS_KEY_SECRET
AWS_REGION=AWS_REGION
AWS_BUCKET=AWS_BUCKET
AWS_URL=AWS_URL
AWS_ENDPOINT=AWS_ENDPOINT

DO_ACCESS_KEY_ID=DO_ACCESS_KEY_ID
DO_ACCESS_KEY_SECRET=DO_ACCESS_KEY_SECRET
DO_REGION=DO_REGION
DO_BUCKET=DO_BUCKET
DO_URL=DO_URL
DO_ENDPOINT=DO_ENDPOINT

MINIO_ACCESS_KEY_ID=MINIO_ACCESS_KEY_ID
MINIO_ACCESS_KEY_SECRET=MINIO_ACCESS_KEY_SECRET
MINIO_REGION=MINIO_REGION
MINIO_BUCKET=MINIO_BUCKET
MINIO_URL=MINIO_URL
MINIO_ENDPOINT=MINIO_ENDPOINT
MINIO_SSL=true

GOOGLE_GCS_PATH=GOOGLE_GCS_PATH
GOOGLE_GCS_BUCKET=GOOGLE_GCS_BUCKET
GOOGLE_GCS_URL=GOOGLE_GCS_URL

ALIYUN_ACCESS_KEY_ID=ALIYUN_ACCESS_KEY_ID
ALIYUN_ACCESS_KEY_SECRET=ALIYUN_ACCESS_KEY_SECRET
ALIYUN_BUCKET=ALIYUN_BUCKET
ALIYUN_URL=ALIYUN_URL
ALIYUN_ENDPOINT=ALIYUN_ENDPOINT
```

7. **edit config.json and adjust the values**

**Example:**

```
{
  "type": "service_account",
  "project_id": "(PROJECT ID)",
  "private_key_id": "(PRIVAT KEY ID)",
  "private_key": "(PRIVAT KEY)",
  "client_email": "(client email)",
  "client_id": "(client id)",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "(client_x509_cert_url)"
}
```

## Usage Examples:

  1. _Resizing an Image:_
  
```
resizedFile, err := controllers.ResizeImage(ctx, fileHeader, "300", "200", "resized_image.jpg")
```

  2. _Exporting to PDF:_

```
exportRequest := ExportPDFRequest{
    OutputName: "output",
    Template:   "template.html",
    Data:       map[string]interface{}{"key": "value"},
}
controllers.ExportPDF(ctx, exportRequest)
```

62sardine empowers developers with a set of powerful tools for managing and exporting files, making it a valuable asset in various applications.


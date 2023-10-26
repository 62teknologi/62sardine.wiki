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
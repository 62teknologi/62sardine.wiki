# What is 62sardine

62sardine is a versatile file management system driven by a robust and flexible Go-based controller. The heart of the system lies in two key controllers: **FileController** and **ExportController**. Let's delve into the features provided by the **FileController**.

## FileController Features:

1. Image Manipulation:

    * Resize Image: Users can dynamically resize images by specifying width and height parameters.
    * Compress Image: Efficiently compress images with varying quality options.

2. Temporary URLs:

    * Generate temporary URLs for files, ensuring secure access for a specified duration.

3. File Operations:

    * Find All: Retrieve a list of files in a specified path.
    * Upload: Seamlessly upload files with options for resizing and compression.
    * Delete: Remove files based on specified paths.

4. Error Handling:

    * Graceful handling of errors with detailed error messages.
Moving on to the ExportController, it provides functionality to export data in different formats.

## ExportController Features:

1. Export to Multiple Formats:

    * CSV: Generate CSV files with specified headings and data.
    * XLSX: Create Excel files with customizable sheets, headings, and data.
    * PDF: Export data to PDF with the ability to customize templates.
2. Template-Based PDF Generation:

    * Utilize HTML templates for PDF generation, providing flexibility in designing output.
    * Customize PDF options such as compression, grayscale, and quality.

3. Error Handling:

    * Robust error handling ensures a smooth user experience.


### Usage Examples:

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
# Metadata Analysis

## 1. Introduction

Metadata is information that describes other data. It can provide details about a file's creation, modification, format, software, or technical properties.

During cybersecurity reconnaissance, metadata analysis can help identify information unintentionally exposed in publicly available documents, images, and other files. It can also support digital forensics and incident investigations.

This document covers metadata fundamentals, common file types, useful tools, practical commands, and responsible handling of findings.

> **Important:** Analyze only files you own, have permission to examine, or are publicly available for an authorized assessment. Metadata may contain personal or confidential information.

---

## 2. What Is Metadata?

Metadata is often described as **“data about data.”**

For example, a photograph contains image data, while its metadata may include:

- Date and time the photograph was taken
- Camera or device model
- Image dimensions
- Software used to edit the image
- GPS coordinates, if recorded

A document may contain metadata such as its author, creation date, modification date, and application used to create it.

Metadata does not necessarily prove who created a file or where it was created. Values can be missing, inaccurate, or modified.

---

## 3. Why Is Metadata Analysis Important?

Metadata analysis can support several cybersecurity activities:

- Identifying information exposed in public files
- Understanding file properties during an investigation
- Reviewing documents before publication
- Supporting digital forensics
- Identifying software or tools involved in file creation
- Detecting inconsistencies that may require further investigation

For an organization, metadata review can help prevent accidental disclosure of internal names, file paths, or other details.

---

## 4. Common Types of Metadata

| Metadata Type | Description | Example |
|---|---|---|
| Descriptive | Describes the content | Title, subject, keywords |
| Technical | Describes technical properties | File type, dimensions, encoding |
| Administrative | Supports file management | Author, creation date, permissions |
| Structural | Describes how data is organized | Pages, layers, sections |
| Location-related | Describes geographic information | GPS coordinates in some images |

The metadata available depends on the file format and the application that created it.

---

## 5. Metadata in Common File Types

### 5.1 Images

Image metadata may include:

- Camera make and model
- Date and time
- Image dimensions
- Orientation
- GPS coordinates
- Editing software

Many images use the Exchangeable Image File Format (EXIF) to store metadata.

### 5.2 PDF Documents

PDF metadata may include:

- Document title
- Author field
- Subject and keywords
- Creation and modification timestamps
- Software used to create the PDF

Some PDFs may also contain embedded files, comments, or other document information.

### 5.3 Microsoft Office Documents

Office documents may contain:

- Author or last editor
- Document title
- Creation and modification dates
- Company or organization field
- Revision information

Metadata can remain in a document even after visible text has been removed.

### 5.4 Audio and Video

Media files may contain:

- Duration
- Codec information
- Device or software details
- Recording date
- Location information, where supported

---

## 6. Common Metadata Analysis Tools

### 6.1 ExifTool

ExifTool is a command-line utility for reading, writing, and editing metadata in many file formats.

Official website:

https://exiftool.org/

Display metadata:

```bash
exiftool image.jpg
```

Display selected metadata fields:

```bash
exiftool -DateTimeOriginal -Make -Model image.jpg
```

Display GPS-related metadata, if present:

```bash
exiftool -GPS:All image.jpg
```

### 6.2 ExifTool for PDF Metadata

```bash
exiftool document.pdf
```

This may display metadata such as title, author, timestamps, and software information, depending on the PDF.

### 6.3 PDF Info

On systems with Poppler utilities installed, `pdfinfo` can display basic PDF properties.

```bash
pdfinfo document.pdf
```

### 6.4 File Command

The Linux `file` command identifies a file's type using its contents and other characteristics.

```bash
file document.pdf
```

This is useful when a file extension may not accurately describe the file format.

---

## 7. Practical Lab: Inspecting Image Metadata

### Objective

Learn how to inspect metadata in an image file using ExifTool.

### Lab File

Use an image you own or a sample image provided for training.

### Step 1: Install ExifTool

On Kali Linux or another Debian-based distribution:

```bash
sudo apt update
sudo apt install libimage-exiftool-perl
```

### Step 2: Inspect the File

```bash
exiftool sample.jpg
```

### Step 3: Review Selected Fields

```bash
exiftool -FileType -ImageWidth -ImageHeight -Make -Model sample.jpg
```

### Step 4: Check for Location Metadata

```bash
exiftool -GPS:All sample.jpg
```

If no GPS fields appear, the image may not contain location metadata.

### Step 5: Record the Findings

| Field | Observation |
|---|---|
| File name | Record the sample filename |
| File type | Record the detected type |
| Image dimensions | Record width and height |
| Camera/device | Record if present |
| Date/time | Record if present |
| GPS information | Present / Not found |

### Expected Learning

After completing this lab, I should be able to:

- Identify common image metadata fields
- Use ExifTool to inspect metadata
- Recognize that metadata may be incomplete or inaccurate
- Document findings without exposing unnecessary personal information

---

## 8. Practical Lab: Inspecting PDF Metadata

### Objective

Review metadata embedded in a PDF document.

### Step 1: Identify the File Type

```bash
file sample.pdf
```

### Step 2: View PDF Properties

```bash
pdfinfo sample.pdf
```

### Step 3: Inspect Additional Metadata

```bash
exiftool sample.pdf
```

### Step 4: Document Relevant Findings

Record only information needed for the authorized assessment, such as:

- Title
- Author field
- Creation and modification dates
- Software information

Do not publish private document details in a public repository or report without authorization.

---

## 9. Understanding Metadata Results

Metadata should be interpreted carefully.

### Metadata May Be Missing

A file may contain no metadata, or an application may remove some fields when exporting it.

### Metadata May Be Incorrect

A timestamp may reflect a device clock, timezone, or file-processing event rather than the exact time the original content was created.

### Metadata Can Be Modified

Metadata fields can often be edited. A field such as `Author` is not, by itself, proof of identity.

### Metadata May Be Sensitive

Metadata may expose information such as:

- Personal names
- Internal usernames
- Organization details
- Local file paths
- Device information
- GPS coordinates

Treat such information as potentially sensitive and report it only when relevant to the authorized objective.

---

## 10. Metadata Analysis in Reconnaissance

Metadata analysis may support reconnaissance by identifying details that are unintentionally included in public files.

A defensive workflow can include:

1. Identify documents or media files within the approved scope.
2. Confirm that the files are appropriate to analyze.
3. Inspect metadata using a suitable tool.
4. Identify potentially sensitive or relevant fields.
5. Verify the findings and their context.
6. Document the result and recommend remediation where appropriate.

Metadata analysis should not be used as a reason to collect unrelated personal information.

---

## 11. Metadata and Digital Forensics

Metadata can provide useful context during digital forensics.

For example, timestamps and software fields may help an analyst understand a file's history. However, metadata should be considered alongside other evidence, such as:

- File contents
- System logs
- File hashes
- Application records
- Evidence-handling documentation

Metadata alone is rarely sufficient to establish exactly what happened.

---

## 12. Common Mistakes

- Assuming metadata is always present
- Treating metadata values as unquestionably accurate
- Assuming an author field proves who created a file
- Ignoring timezone differences in timestamps
- Confusing file modification time with original creation time
- Publishing sensitive metadata in a public report
- Modifying original evidence during an investigation
- Failing to record which tool and command were used

For forensic work, preserve the original file and perform analysis on a verified copy whenever possible.

---

## 13. Privacy and Ethical Considerations

Follow these principles during metadata analysis:

1. Analyze only files within the authorized scope.
2. Avoid collecting unrelated personal information.
3. Do not publish GPS coordinates, private names, or internal paths unnecessarily.
4. Preserve original evidence when conducting an investigation.
5. Document the source and method of collection.
6. Handle sensitive findings securely.
7. Follow applicable laws, organizational policies, and responsible disclosure procedures.

Before publishing a document or image, review whether its metadata reveals information that should not be shared.

---

## 14. Key Takeaways

- Metadata is information that describes a file or other data.
- It may include technical, descriptive, administrative, or location-related details.
- ExifTool is a widely used utility for inspecting metadata.
- Metadata can help with reconnaissance, privacy reviews, and digital forensics.
- Metadata may be missing, inaccurate, or modified.
- Sensitive metadata should be handled responsibly.

---

## 15. Interview Questions

### Q1. What is metadata?

Metadata is information that describes other data, such as a file's properties, creation details, or technical characteristics.

### Q2. What is EXIF?

EXIF is a metadata format commonly used by digital cameras and image files to store information such as camera settings, timestamps, and sometimes GPS coordinates.

### Q3. What is ExifTool used for?

ExifTool is a utility used to read, write, and edit metadata in many file formats.

### Q4. Can metadata reveal a file's location?

Sometimes. Images may contain GPS coordinates, but location data is not always present.

### Q5. Is metadata always accurate?

No. Metadata may be missing, incorrectly configured, or modified.

### Q6. Why is metadata relevant to cybersecurity?

It can reveal information that supports security assessments, privacy reviews, reconnaissance, and digital forensics.

### Q7. What is the difference between file content and metadata?

File content is the main information in a file. Metadata describes properties or context about that file.

### Q8. How can metadata create a privacy risk?

It may expose personal names, device details, timestamps, local paths, or location information.

### Q9. Why should original evidence be preserved?

Preserving the original helps maintain evidence integrity and allows findings to be verified.

### Q10. What should be done if sensitive metadata is found?

Handle it securely, avoid unnecessary disclosure, verify its relevance, and report it through the appropriate authorized process.

---

## 16. References

- ExifTool: https://exiftool.org/
- ExifTool Documentation: https://exiftool.org/TagNames/
- Adobe PDF Reference: https://opensource.adobe.com/dc-acrobat-sdk-docs/
- Poppler Utilities: https://poppler.freedesktop.org/
- NIST Computer Forensics Resources: https://www.nist.gov/itl/ssd/software-quality-group/computer-forensics-tool-testing-cftt

---

## 17. Learning Note

During my cybersecurity training, I learned how metadata can provide useful context about documents, images, and other files.

I explored common metadata fields, used command-line tools to inspect sample files, and learned why metadata should be verified and handled carefully.

This document is part of my ongoing cybersecurity learning and practical training notes.

**Learning | Practicing | Improving**

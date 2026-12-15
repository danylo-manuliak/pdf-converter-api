# Universal PDF Converter API

A small REST service that converts uploaded files to PDF. It detects the file type from the file contents, sends it to the right converter and returns the PDF in the response. It also converts DOCX to HTML.

## Supported formats

| Input | Engine |
|---|---|
| **Office documents**: DOC/DOCX, XLS/XLSX, PPT/PPTX, ODT/ODS/ODP, RTF, TXT, CSV, HTML and other LibreOffice formats | LibreOffice (headless) |
| **Images**: PNG, JPEG | pdf-lib (one page sized to the image) |
| **EPUB** | unzip → combine chapters into HTML → Puppeteer prints it to A4 PDF |
| **DOCX → HTML** | mammoth |

## Features

- **Content-based type detection** with `file-type` (magic bytes), falling back to the file extension
- One `POST /convert` endpoint for all formats; the result comes back inline as `application/pdf`
- Uploaded files are processed as temp files and deleted after conversion
- **Swagger UI** at `/docs`
- **Docker image** with LibreOffice preinstalled

## Tech stack

Node.js · TypeScript · Express · Multer · LibreOffice · Puppeteer · pdf-lib · mammoth · file-type · Swagger

## API

| Method | Route | Description |
|---|---|---|
| `POST` | `/convert` | Convert a file to PDF (`multipart/form-data`, field `file`) |
| `GET` | `/convert/ping` | Health check |
| `GET` | `/docs` | Swagger UI |

```bash
curl -F "file=@report.docx" http://localhost:8000/convert -o report.pdf
```

## Getting started

### Docker

```bash
docker build -t pdf-converter-api .
docker run -p 8000:8000 pdf-converter-api
```

### Locally

LibreOffice must be installed and available as `libreoffice` in `PATH`.

```bash
npm install
npm run dev        # ts-node-dev with reload
# or
npm run build && npm start
```

| Variable | Description |
|---|---|
| `PORT` | HTTP port (default `8000`) |

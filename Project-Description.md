# Resources
[Metadata needed for PDFA](https://github.com/pikepdf/pikepdf/blob/main/src/pikepdf/models/metadata.py)


````python
with pikepdf.open(fn, allow_overwriting_input=True) as pdf:
    with pdf.open_metadata(set_pikepdf_as_editor=False) as meta:
        meta["dc:title"] = "Tutorial 7"
        meta["dc:language"] = "en-US"
        meta["dc:language"] = "de-DE"
        meta["dc:creator"] = ["John Doe"]
        meta["dc:description"] = "Example for PDFA"
        meta["dc:subject"] = "Example for PDFA"
        meta["pdf:Keywords"] = ""
        meta["pdf:Producer"] = f"py-pdf/fpdf{FPDF_VERSION}"
        meta["xmp:CreatorTool"] = __file__
        meta["xmp:CreateDate"] = datetime.now().isoformat()
        # specify that this file shall be a PDFA Document with Conformance to -2B
        meta["pdfaid:part"] = "2"
        meta["pdfaid:conformance"] = "B"
    pdf.save()
````

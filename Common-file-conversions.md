# Document format conversions

This service will rely on service providers uploading content in yet-to-be-defined
formats that include word processing files, slide decks and spreadsheets.

None of these formats are web-friendly or accessible, this is a collection of a few
methods of potentially improving the user experience.

## Portable Document Format (PDF)

### Converting a slide deck to PDF

Using [LibreOffice](https://www.libreoffice.org/) in headless mode:

```bash
soffice --headless --convert-to pdf sample.odp
```
![Screenshot from 2020-02-29 10-33-05](https://user-images.githubusercontent.com/128088/75605894-ec2f8c00-5ade-11ea-8544-5bf405458112.png)

## Portable Network Graphics (PNG)

### Creating a PNG image of the first slide

Similarly, if we only want an image of the **first slide** we can use the same technique, except specifying an output format of `png`:

```bash
soffice --headless --convert-to png sample.odp
```

![Screenshot from 2020-02-29 10-33-18](https://user-images.githubusercontent.com/128088/75605895-f3ef3080-5ade-11ea-92c6-da0a1cfc1aae.png)

### Creating a PNG image of every slide

Unfortunately, LibreOffice's headless mode doesn't appear to support an option for looping through slides/tabs/pages and export each sequentially. Thankfully, [ImageMagick](https://imagemagick.org/index.php) does.

This means a two-stage process is required:
1) Converting the presentation to PDF
2) Generating an image per page in the PDF

We can use the `convert` command to batch convert the entire slide deck. Note the `%04d` in the output filename makes ImageMagick pad each number so that it's `4` digits (0000, 0001, etc).

```
convert sample.pdf sample-%04d.png
```

![Screenshot from 2020-02-29 10-36-44](https://user-images.githubusercontent.com/128088/75605952-d2db0f80-5adf-11ea-9048-749b95baa7c6.png)



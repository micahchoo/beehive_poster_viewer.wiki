# The Narrative Files

The narrative tour portion of a poster is stored in XML files. These files are controlled by a Git repository. If you need guidance on how to edit or add these files in GitHub, refer to the [instructions for editing git and GitHub](github.md). The narrative files are located in the `narrative` directory, within a subdirectory named after the poster's short name, and finally in a file named by language. For instance:

```
./narrative/mr/en.xml
```

This file contains the data for the poster referred to as `mr` in the posterViewer URL, for English (`en`).

## XML Structure

### Header Information

The XML file begins with an opening `<data>` tag, followed by a `<title>` and `<link>` tag. These tags provide the name of the poster as it should be displayed in the posterViewer and a URL that links to the poster's page on the website.

Example:

```xml
<data>
  <title>
      Mesoamérica Resiste (Front) from the Beehive Design Collective
  </title>
  <link>
    http://beehivecollective.org/beehive_poster/mesoamerica-resiste/
  </link>
```

### Scene/Story List

Next, the file contains multiple `<story>` tags, all wrapped in a single `<stories>` tag. Each `<story>` tag defines a scene, including a title, text, and the boundaries of the poster that should be focused on for that scene.

Example:

```xml
<story>
  <label>The Colonizers' view</label>
  <region
    x="0"
    y="0"
    width="1.0"
    height="1.0"
  />
  <html>
    This poster folds to create a square with shutters that open to a larger image inside. With the shutters closed, the outside of the poster resembles an old Spanish conquistador’s map
    of Mesoamerica. The map is a top-down look at the region and
    draws parallels between colonial history and modern-day capitalism. Outsiders who have no connection with the land have drawn this map, with motives of extraction and profit.
  </html>
</story>
```

### Finding Region Boundaries

To determine the correct `x`, `y`, `width`, and `height` values for the region, use the posterViewer in admin mode. Add `&admin=true` to the end of a posterViewer URL. While pressing shift, drag a selection on the image. This will open the annotorious editor, where you can add placeholder text. After adding the annotation, a popup will show a snippet that you can edit and add to the narrative XML file. This snippet contains the region's coordinates for the story.

### Drawing Tool

In admin mode, you also get a button to cycle between using a rectangle or a polygon as an annotation selector.

### Narrative Text is HTML

The text between the `<html>` tags is the narrative for a particular scene. If it's a single paragraph, you can insert the text directly without HTML tags. For multiple paragraphs, use `<p>` tags. You can also use other HTML tags, such as `<a>` for links or `<h4>` for subheadings.

Since it's HTML, ensure the text is valid HTML:

- Use `&lt;` for `<`
- Use `&gt;` for `>`
- Use `&amp;` for `&`

Additionally, close all HTML tags because they are within an XML file. For instance, close a `<p>` tag with a `</p>`.

## Validating the XML File

To ensure the XML file is valid, save it with a `.xml` extension. Open it in a web browser like Chrome (File > Open, navigate to the file). If there are no error messages, the file is valid. If you see an error message, there are issues with the XML tags, and the posterViewer won't be able to read the file.

## Editing or creating a narrative XML file

1. Setting up the header information with `<title>` and `<link>` tags.
2. Defining scenes with `<story>` tags, including region boundaries and narrative text.
3. Using admin mode in posterViewer to find the correct region coordinates.
4. Ensuring all narrative text is valid HTML within the `<html>` tags.
5. Validating the XML file by opening it in a web browser to check for errors.
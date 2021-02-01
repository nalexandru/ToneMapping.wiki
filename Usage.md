1. Enable the Beauty canvas before rendering
  * The setting can be found in Render Settings > Advanced > Canvases

![Render Settings](https://raw.githubusercontent.com/wiki/nalexandru/ToneMapping/images/RenderSettings.PNG)

2. After the render is complete go to Render > Tone Mapping
![Tone Mapping Window](https://raw.githubusercontent.com/wiki/nalexandru/ToneMapping/images/ToneMapping_Window.PNG)

3. Click "Load Image" and select the Beauty canvas EXR
  * The file is saved in the same location as the rendered image, in a directory called <render image>_Canvases

4. Select the tone mapping operator and adjust the exposure as desired. You can also adjust the gamma if needed.
![Tone Mapping Window ACES](https://raw.githubusercontent.com/wiki/nalexandru/ToneMapping/images/ToneMapping_Window_ACES.PNG)

5. When done, click "Save Image" to save the image. The suported formats are TGA, PNG, BMP and JPEG.

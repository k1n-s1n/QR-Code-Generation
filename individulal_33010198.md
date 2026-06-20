**Student ID: 33020957**

- `Branch name:` lo010198-requirements
- `Individually created module(s):` `qr_gui.py`,`qr_slideshow.py`, and parts of  `qr_code_util.py` and `main.py`.
- Link to merge of individual branch to main:
    Unfortunatley I made the mistake of purely working in the main branch from an very early point in development so I can only provide the commits from the main branch history as proof.
  https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/commit/8994ec837621fef8515b79d0f25474b5a2be17b0
  https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/commit/3c14a47e8f204166a921d9d6ba2266bfc4f88686

---

## Key function/method(s)

- `qr_gui.ensure_image`
- `qr_gui.show`
- `qr_gui.do_save`
- `qr_gui.do_slideshow`
- `qr_slideshow.create_slides`
- `qr_slideshow.show`
- `qr_slideshow.next_slide`
- `qr_slideshow.prev_slide`
- `qr_slideshow.update_display`

---

## designed to: (corresponding to key functions as above)

- `ensure_image`: Ensures a PIL Image object is created from various input types (PIL Image, numpy array, or file path)
- `show`: Displays the generated QR code image in a GUI window with canvas drawing
- `do_save`: Saves the currently displayed QR code image to a file with user-selected filename
- `do_slideshow`: Initiates the slideshow mode to cycle through multiple QR codes
- `create_slides`: Generates a list of QR code images from a list of input strings
- `show`: Displays the slideshow window and renders the first slide
- `next_slide`: Advances to the next QR code in the slideshow sequence
- `prev_slide`: Returns to the previous QR code in the slideshow sequence
- `update_display`: Refreshes the canvas with the current slide's QR code image


---

## dependencies

- `qr_gui.py` imports:
  - `qr_code_util.QR_Code`
  - `qr_slideshow` module

- `qr_slideshow.py` imports:
  - `qr_code_util.QR_Code`
  - `PIL` (Pillow) for image handling
  - `tkinter` for GUI components

- `main.py` imports:
  - `qr_gui.py`

---

## Not robust to

- Not robust to very large image dimensions (may cause display/memory issues)
- Not robust to invalid file paths when saving
- Not robust to missing Tkinter or PIL libraries
- Not robust to unsupported image formats when loading from file
- Not robust to rapid slide transitions in slideshow (may cause lag)
- Not robust to generating slideshows with very large lists of QR codes

---

## Demonstrating functionality

My enhancement focused on providing a user-friendly GUI interface and slideshow capability for viewing and managing QR codes. I began by designing a clean Tkinter interface that displays generated QR codes with intuitive controls. The philosophy was to make QR code generation accessible and interactive, allowing users to not only generate codes but also save them and learn of the process in sequence. I implemented the slideshow feature to handle batch processing of multiple text inputs, creating a visual presentation mode that cycles through stages of QR generation. The GUI design keeps image handling separate from the core QR algorithm, ensuring that display functionality doesn't interfere with generation logic. This enhancement is instrumental because it transforms the command-line QR generator into a practical interactive and educational application with save functionality.

---

## Example integration

``` python
def do_save():
    try:
        file_path = filedialog.asksaveasfilename(
            defaultextension=".png",
            filetypes=[("PNG files", "*.png"), ("All files", "*.*")]
        )
        if file_path:
            self.current_image.save(file_path)
            messagebox.showinfo("Success", f"QR code saved to {file_path}")
    except Exception as e:
        messagebox.showerror("Error", f"Failed to save: {str(e)}")
```

The GUI integrates save functionality using Tkinter file dialogs. When the save button is clicked, `do_save()` opens a file browser allowing users to choose location and filename. The current QR code image is saved using PIL's save method, with error handling to display user-friendly messages.

- `One usage example`

`do_slideshow()`  
Accepts a list of text strings, generates corresponding QR codes, and opens an interactive slideshow window where users can navigate forward/backward through the codes using GUI buttons.

- `One idiomatic Python snippet`

I used list operations to generate multiple QR codes:

```python
def create_slides(self, texts):
    self.slides = [QR_Code(text).matrix for text in texts]
    self.current_slide = 0
    self.show()
```

This is idiomatic Python because it's concise and leverages list comprehensions rather than manual loops. Using direct assignment with list operations is more readable and efficient than iterating and appending. The code is clear about intent and maintains separation of concerns by delegating QR generation to the QR_Code class.

- `Issues faced and things I'd do differently`

Image format conversion issues when switching between PIL Image objects and numpy arrays.  
Canvas sizing and scaling issues to properly display QR codes at different resolutions.  
File path handling on Windows for save functionality (fixed by using tkinter file dialogs).  
Slideshow state management when navigating between slides.  
Tkinter event binding conflicts with rapid button clicks.

I would approach the project differently by implementing image caching to improve slideshow performance with large batches.  
I would add a configuration panel to allow users to adjust image size and display settings.  
I would implement keyboard shortcuts (arrow keys) for slideshow navigation in addition to button controls.

- `Screenshots of GUI and slideshow working`

<p align="center">
  <img src="Images\IDV_QR_Gen_GUI2.png" alt="QR GUI" width="300">
</p>

QR code displayed in GUI window with the canvas showing a generated QR code and control buttons (Generate, Save, Slideshow).

<p align="center">
  <img src="Images/QR_SaveAs.png" alt="Save Dialog" width="300">
</p>

Save feature functioning properly - the file dialog when user clicks the Save button to export QR codes.

<p align="center">
  <img src="Images/QR_Slideshow.png" alt="Slideshow" width="300">
</p>

Slideshow display showing multiple QR codes in sequence with Previous/Next buttons for navigation.




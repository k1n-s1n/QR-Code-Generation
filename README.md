## Info

Module code: **CS2PP**

Assignment Report Title: **Python Application Group Project**

## Effort allocation

Students: 

* Finlay Campbell → um013833 effort = 100%
* Muhsin Ahmed → lo010198 effort = 100%
* Max Chambers → pw020957 effort = 100%
* Bahri Berisha → fh027178 effort = 100%
* Adam Zemni → qo027415 = 100%

Actual hours spent: 30 hrs/each

Which Artificial Intelligence tools used: ChatGPT

CSGitLab Project Repository URL:https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/tree/main?ref_type=heads

## Overview

This is an interactive Python application featuring a user-friendly GUI that generates QR codes from text input. The application implements a complete QR code generation pipeline supporting Version 1 QR codes with ECC Level L and produces standards-compliant, scannable codes.

**Key Features:**
- **QR Code Generation:** Input any text string to generate a corresponding scannable QR code
- **Interactive GUI:** Tkinter-based interface with canvas display and intuitive controls
- **Audit Logging:** Every QR generation is recorded with timestamp, UUID, parameters, and success/failure status
- **Analytics & Visualization:** Two chart types display usage patterns and success rates over time
- **Batch Processing:** Slideshow mode for viewing and managing multiple QR codes sequentially
- **Save Functionality:** Export generated QR codes as PNG images

**Core Enhancement:** The application implements QR code decoding - given a QR code image, the system can detect modules, extract bits, and decode the original text. 

## installation and running the App

* Please first activate venv (os dependent) and install the dependencies:
``` bash
py -m venv venv
```

``` bash
.\venv\Scripts\Activate.ps1
```

``` bash
pip install -r requirements.txt
```

* To run the program please run from 
``` bash
python3 main.py (args)
```

* `Upon opening of the program you are greeted by several options`

1. Click OK on the Security & Privacy Warning
2. Press the 'Show Slideshow button'
3. Press the 'Info' button
4. Select Version and ECC from dropdown menus (Ver - Auto, 1, 2 + ECC - Auto, L, M, Q, H)
5. Input text into the textbox - then click 'Generate'
6. Upon Successful QR generation
    * Save PNG - saves QR code as PNG
    * Scan QR code - scans QR code
7. Upon Successful or Unsuccessful QR generation
    * Clear Logs - clears logged generation attempts from .csv and charts.
    * ECC Frequency - displays an ECC level frequency bar chart
    * Success vs Fail - displays a line graph plotting successful vs failed gen attempts over time
8. When finished click close to close out of the application



## Architecture Diagram + Component Explanation

* Diagram showing structure/dependencies/input/outputs
* Simple diagram (ASCII art or embedded image)
* Explain what modules call what
* How you learned to use reedsolo and where you used it

```mermaid
flowchart LR
  U[User] --> GUI[qr_gui.py]
  GUI -->|Generate| GEN[qr_code_util.py generate_qr]
  GEN --> LOG[audit_log_request]
  LOG --> CSV[(logs/qr_audit_log.csv)]
  GEN --> GUI
  GUI -->|ECC Frequency| A1[qr_analytics.py show_ecc_bar_chart]
  GUI -->|Success vs Fail| A2[qr_analytics.py show_success_fail_line_chart]
  A1 --> CSV
  A2 --> CSV
```

Inputs: text, requested version, requested ECC, button clicks, image file (scanner)

Outputs: QR image display, saved PNG file, CSV audit log row, matplotlib charts, warnings/errors

## QR Generation Demonstration (Version 1, ECC L, Mask 0)

The application generates QR codes from 5 demonstration strings, creating both visual output and detailed generation logs.

**Demo Strings:**
1. [demo_1.txt](src/demo_1.txt) - Standard alphanumeric text
2. [demo_2.txt](src/demo_2.txt) - Mixed case and numbers
3. [demo_3.txt](src/demo_3.txt) - Special characters and Unicode
4. [demo_4.txt](src/demo_4.txt) - Extended ASCII input
5. [demo_5.txt](src/demo_5.txt) - Edge case testing

Each demo file contains test input strings that are processed by the QR generator, producing scannable codes and audit log entries.

## Interactive Demo Evidence

* Embedded screen recording showing GUI producing 5 strings 
1 known
2 We've succeeded!
3 ~¡256_-_aA&ñ
4 From α to ɷ...
5 Sugarplum_Fairy_Nightmare
* Static QR image for test string 2
* Evidence CI passes (badge or screenshot)

Video can be found in Images under the name DemoVideo.mov.  Gitlab does not natively support video embedding.

In the video, I screenrecorded the camera of my phone, which has a built in QR code scanner.  This showcases the 
QR code being successfully generated (for valid codes).

## Enhancement List 

* List each enhancement + who did it

- Extend the Version 1 Level-L encoding to enable flexible creation QR codes at Versions 1 & 2
and Levels L, M, Q, and H. This will, be default, include automatic determination of the
lowest level of error correction that can fit the user’s data. Additionally, provide Version and
Level selection options to the user, supplying warnings where appropriate and notification
about capacity for the selected combination. Log QR version and ECC level characteristics
and report them to the user.

Enhancement completed by Bahri (Bahri branch)

- Introduce a data-logging component that tracks when and how QR codes are generated.
Each time a QR is requested, use pandas and an external file to record: timestamp, unique
ID, text content, version, error correction level, mask pattern, user-selected options,
generation success. Given logs of accumulated use, allow the user to inspect a display of
simple analytics (e.g., a bar chart of the frequency of ECC level selection or a line chart
comparing successful and failed generation attempts over time).

Enhancement completed by Max Chambers (pw020957-requirements branch)

- Challenging. Implement the reverse process. Given an image of a QR code (e.g., user-
loaded to the application), detect the modules, extract the bits, and decode the text.
Assume the image is a well-formed standard QR of group-implemented specification (e.g., in
the standard perspective, black and white squares).

Enhancement completed by Finlay Campbell (um013833-enhancement branch)

- UI and Slideshow Enhancement: Developed Tkinter interface with QR canvas display, save functionality, and batch slideshow mode. Maintains separation between display and core generation logic for an interactive, educational application.

Enhancement completed by Muhsin Ahmed (lo010198-requirements branch)

- Developed a simple monitoring function that logs basic information about every attempt to generate a QR code. These records can be
examined over time to provide a basic summary of usage trends and dependability, along with a few visual summaries to help the user 
comprehend how the generator is used and the frequency of errors.

Enhancement completed by Adam Zemni

## Programming Paradigms Summary

### Object-Oriented Programming (OOP)

Used extensively throughout the project for code organization and modularity:

**Example - QR_Code Class:** [qr_code_util.py](src/qr_code_util.py)
```python
class QR_Code:
    def __init__(self, text, version=1, ecc_level='L'):
        self.text = text
        self.version = version
        self.ecc_level = ecc_level
        self.matrix = self.generate()
```
Encapsulates QR generation logic with state management and methods for matrix creation, encoding, and error correction.

### Functional Programming

Utilized for data transformation and analysis:

**Example - Analytics with Pandas:** [qr_analytics.py](src/qr_analytics.py)
```python
df["timestamp"] = pd.to_datetime(df["timestamp"], errors="coerce")
grouped = df.groupby(["date", "success"]).size().unstack(fill_value=0)
grouped.plot(kind="line", marker="o")
```
Functional approach using method chaining and higher-order functions for data grouping, filtering, and visualization.

### Imperative Programming

Used for core QR algorithm implementation:

**Example - QR Matrix Generation:** [qr_code_util.py](src/qr_code_util.py)
```python
for i in range(size):
    for j in range(size):
        if (i < 9 and j < 9) or (i < 9 and j >= size - 8):
            matrix[i][j] = 1  # Finder patterns
        elif i >= size - 8 and j < 9:
            matrix[i][j] = 1  # Timing patterns
```
Direct step-by-step control flow with loops and conditionals for algorithmic implementation.

## Weaknesses and Flaws

**QR Code Generation Limitations:**
- **Version Support:** Only supports Version 1 (21×21 module) QR codes, limiting data capacity to ~41 characters
- **ECC Level:** Fixed to Error Correction Level L; no flexibility for higher error resilience (M, Q, H levels unavailable)
- **Color Scheme:** Restricted to black modules on white background; no color customization
- **Module Size:** Static module sizing may appear too small or large depending on display resolution

**Performance Considerations:**
- **Large Batch Processing:** Slideshow with very large lists of QR codes may experience lag during navigation
- **Concurrent Access:** Audit log CSV is not robust to concurrent writes from multiple application instances
- **Chart Rendering:** Large log files can cause matplotlib chart generation to slow significantly

**User Experience:**
- **Character Support:** Not robust to displaying certain extended Unicode characters in error messages
- **File Path Handling:** Logging relies on consistent directory structure; moving files can break log file references
- **Input Validation:** Minimal validation on input string length before generation attempt; fails silently on oversized inputs 

## All Enhancements Working Together Demonstration

* Evidence they all work in final merged app (screen recording is ideal)

## Links to Reflections

* [Link to group_reflection.md](https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/blob/main/group_reflection.md?ref_type=heads)
* [Link to individual_33020957.md](https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/blob/main/individual_33020957.md?ref_type=heads)
* [Link to individual_33027187.md](https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/blob/main/individual_33027178.md?ref_type=heads)
* [Link to individual_33010198.md](https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/blob/main/individual_33010198.md?ref_type=heads)
* [Link to individual_33013833.md](https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/blob/main/individual_33013833.md?ref_type=heads)


## References + AI toolusage Management

* External references
* Short description of how AI tools were used:  AI was used to support work, when issues arised, helping us seamlessly contribute quickly and meaningfully.
It was not depended on at all, and only used as support for bug fixing or boilerplate coding.  Every addition, deletion, or change made using AI was heavily
scrutinized for accuracy, security and correctness by one or more of the group members.



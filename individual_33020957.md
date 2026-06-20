**Student ID: 33020957**

- `Branch name:` pw020957-requirements
- `Individually created module(s):` `qr_analytics.py` and parts of `qr_logging.py`, `qr_code_util.py`, and `qr_gui.py`
- Link to merge of individual branch to main:  
  https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/merge_requests/1

---

## Key function/method(s)

- `show_ecc_bar_chart`
- `show_success_fail_line_chart`
- `_json_safe`
- `generate_qr`
- `log_step`
- `audit_log_request`
- `do_ecc_chart`
- `do_success_fail_chart`

---

## designed to: (corresponding to key functions as above)

- Load audit log CSV and display bar chart showing how often each ECC was used
- Load audit log CSV and gather generation attempts, plotting them as a successful/failed attempts line chart
- Convert objects that aren't JSON serialisable into equivalents that won't crash
- Generate a QR code matrix from input string, record demo logs, and write an audit row (timestamp, id etc.)
- Appends a readable log entry to `self.logs` list to generate and export
- Append one row to audit CSV using standardised data (timestamp, uuid, text, version etc.)
- Button callback runs ECC bar chart and returns error message upon failure
- Button callback runs success/failure chart and returns error message upon failure

---

## dependencies

- `qr_gui.py` imports:
  - `qr_code_util.QR_Code`
  - `qr_analytics.show_ecc_bar_chart`
  - `qr_analytics.show_success_fail_line_char`

- `qr_code_util.py` imports:
  - `QR_Demo_Logger` from `qr_logging.py`

- `main.py` imports:
  - `qr_logging.py`

---

## Not robust to

- Not robust to very large log files (charts may become slow)
- Not robust to concurrent writes to CSV
- Not robust to displaying certain characters
- Not robust to versions of QR's other than version 1 (21 x 21)

---

## Demonstrating functionality

For my enhancement I centered my philosophy around the QR generation being observable and measurable so we may see what has happened and can visualise usage in logs. I began by reading the brief to identify the data needed to be recorded for each request (timestamp, unique ID, text content, version, ECC level, mask pattern, user options, success/failure). I then added a logging device into the QR generation workflow so that generation attempts would write a row to a CSV file. I designed the code to keep logging as separate from the core QR algorithm as possible to the end that it still generates code as it did before making the enhancement while also producing structured data in a log for analysis. This enhancement is instrumental to the whole project because it allows the group to view outputs over time and not just single meaningless outputs. The audit log serves as an actual record of how the QR generator was used and when it failed, turning those eventualities into visual graphs which improves debugging and supports testing for others.

---

## Example integration

``` python
def do_ecc_chart():
    try:
        show_ecc_bar_chart()
    except FileNotFoundError:
        messagebox.showinfo("Logs", "No log file found yet. Generate a QR first.")
```

The GUI integrates my analytics moduleusing Tkinter button callbacks. When ECC Frequency is clicked `show_ecc_bar_chart()` is called and load the audit CSV into pandas and group the data (ECC levels, success/failures etc.) and display result using matplotlib. The gui has the calls in try/except so missing logs produce an error message instead of crashing.

- `One usage example`

`show_success_fail_line_chart()`  
Reads audit log csv, groups qr attempts by date and success/failure and plots over time in a line chart.

- `One idiomatic Python snippet`  
I used a pandas grouping

```python
df["timestamp"] = pd.to_datetime(df["timestamp"], errors="coerce")
df = df.dropna(subset=["timestamp"]).sort_values("timestamp")

...

df["date"] = df["timestamp"].dt.date
grouped = df.groupby(["date", "success"]).size().unstack(fill_value=0)
grouped.plot(kind="line", marker="o")
```

It is idiomatic pyhton because it uses high level pandas operations like grouping rather than manual loops. The code is concise but also readable and it uses standard python (pandas and matplotlib).  
This is better than generic code because pandas are faster, clearer and easy to adapt rather than looping over rows and manually counting taking longer and potentialy breaking like generic code might.

- `Issues faced and things I'd do differently`  
Module/import issues e.g, name conflict, ModuleNotFound error etc.  
Missing dependencies e.g. Pylance couldn't resolve  
Pathing issues e.g. log file not found depending on directory (fixed by using LOG_PATH)  
JSON serialisation errors e.g. set is not JSON serialisable when using non JSON types/sets (fixed by using `_json_safe`)

I would approach the project differently by using one log location consistently and ensuring gui and analytics both use that path.  
I would add unit tests/scripts to generate logs to identify issues without using only the GUI.

- `Screenshots of charts/buttons working`

<p align="center">
  <img src="Images/IDV_QR_Gen_GUI.png" alt="Logo" width="300">
</p>

Generating a QR triggers audit logging and a new row is appended to logs/qr_audit_log.csv with the data timestamp, UUID, chosen version/ecc, options and success/failure.

![Logo](Images/Audit_Log_Ex.png)

Each QR gen writes a single row including the required fields as in the brief (timestamp, unique ID, text, version, ECC level, mask pattern, options, success/failure).

<p align="center">
  <img src="Images/Text_Too_long_Error.png" alt="Logo" width="300">
</p>

![Logo](Images/Forced_Error_Log.png)

When gen fails it logs success=False and gives an error message.

<p align="center">
  <img src="Images/ECC_Eg_Chart.png" alt="Logo" width="300">
</p>

ECC is on the x-axis and count on the y-axis.  
Analytics reads the CSV log via pandas and plots frequency of ECC selections.

<p align="center">
  <img src="Images/Success_Vs_Fail_Chart.png" alt="Logo" width="300">
</p>

Pandas groups log rows by date and success = true or false, plotting success vs failure over time. The example generations didn't take place over enough time to create a line as I had already cleared the logs.

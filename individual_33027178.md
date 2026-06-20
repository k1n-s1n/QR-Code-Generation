**Student ID: 33027178**

- `Branch name:` Bahri
- `Individually created module(s):` Parts of qr_code_util.py, qr_gui.py
- Link to merge of individual branch to main: https://csgitlab.reading.ac.uk/cs2pp1/cs2pp_2/-/merge_requests/3

---

## Key function/method(s)
- `_fit_parameters(self)`
- `apply_format_info(self, matrix, reserved, mask)`
- `show_security_notice(self):`
- `show_implementation_info(self):`


---

## designed to: (corresponding to key functions as above)
- Iterates through available QR versions (1&2) and ECC levels to determine optimal configuration that fits the user's data length.
- Dynamically calculates 15-bit formation information using BCH error correction and bitwise operations to support ECC levels.
- Displays warning popup upon application launch to alert users about potential phishing risks and data privacy concerns
- Provides transparency to user by displaying summary of data modelling, input handling and security measures




---

## dependencies
`_fit_parameters(self)` relies on QR_CAPCITY dictionary for byte limits and `self.string_to_encode`
`apply_format_info` Depends on `ECC_FORMAT_BITS` lookup table and operates directly on NumPy matrix
`show_security_notice / show_implementation_info` Dependant on tkinter.messagebox for rendering GUI popups.

---

## Not robust to
`_fit_parameters(self)`: Input data that exceeds maximum capacity of Version 2 Level L returns False, should suggest a higher version
`apply_format_info` Invalid mask patterns or ECC keys not present in lookup table, which would cause key errors or incorrect format strings

---

## Demonstrating functionality
My contribution enables the application to switch between QR version 1 (21x21) and version 2 (25x25) seamlessly. When a user selects auto, `_fit_parameters(self)` calculates the best fit based on input length. The GUI updates immediately to reflect these changes, and the `show_security_notice(self):` appears to launch to satisfy data protection requirements.


---

## Example integration

```
# Inside generate_qr() in qr_code_util.py
def generate_qr(self):
    
    # 1. Determine Version/ECC
    if not self._fit_parameters():
        self.audit_log(request_id, False, error="Capacity exceeded")
        return False
        
    # 2. Get Bits using the determined Version capacity
    bits = self.get_qr_bits
```
The `_fit_parameters` method is directly integrated into the main generation pipeline. It is called before any matrix construction begins


- `One usage example`
```
`_fit_parameters:

# Determines that 'Hello World' fits in V1-H, but a long URL might force V2-L
# Result: self.version and self.ecc_level are now updated (e.g., to 2 and 'M')
success = self._fit_parameters()
```
- `One idiomatic Python snippet`
```
QR_CAPACITY = {
    1: {'L': (19, 7), 'M': (16, 10), 'Q': (13, 13), 'H': (9, 17)},
    2: {'L': (34, 10), 'M': (28, 16), 'Q': (22, 22), 'H': (16, 28)}
}

# Usage inside _fit_parameters to cleanly access limits
max_data, _ = QR_CAPACITY[v][e]
```
I used a nested dictionary structure to map QR capacities. This is idiomatic because it avoids any complex if/elif chains, uses Python's efficient hash lookups and makes the data structure easily extensible.

- `Issues faced and things I'd do differently`
I initially struggled with the BCH error correction math for `apply_format_info`. Debugging the bitwise operations was difficult as any single bit flip would leave the QR code be unreadable by scanners.
What I did to resolve this was verify my output against online QR generators to ensure my calculated format strings matched known valid outputs for specific Version/ECC combinations.
If I were to redo this, I would implement a dedicated BitStream class. This would handle the bit manipulation logic more robustly, because manipulation of raw strings of 0s and 1s is memory inneficient and is prone to string index errors.


- `Screenshots`

![Logo](Images/Security___Privacy_Warning.png)
![Logo](Images/QR_System_Info.png)
![Logo](Images/IDV_QR_Gen_GUI2.png)




Student ID: 027415


**Building a real Version 1 QR generator**

We were compelled to translate the QR standard into specific engineering processes in the first stage, which included byte-mode encoding, mode bits, length bits, terminator/padding, Reed-Solomon integration, and matrix building with reserved patterns and a legal data placement path. At first, it was simple to misjudge how "strict" the QR structure is: a superficially comparable matrix may nevertheless fail scanning if format information is inaccurate, reserved parts are overwritten, or the zigzag arrangement fails to properly skip timing/finder portions.

**Interavtive GUI**

The project began to feel like a finished product as it reached Stage 2. In addition to anticipating user errors, we had to transform the numerical matrix representation into an image and show it in an intuitive manner. Our interface is more than just a "QR output window"; it must actively promote safe usage and prevent common misuse, since the brief specifically highlights error handling, data protection, and warnings about hazards like phishing schemes.
## Problem Description


### Repository

The project files should be pulled from the following repository:
👉 https://github.com/abmegypt/interview-test

### The Task

You are asked to build a system that can interact with the **Google reCAPTCHA demo page**:
👉 [https://www.google.com/recaptcha/api2/demo](https://www.google.com/recaptcha/api2/demo)

The system will consist of two parts:

* **`main.py`**

  * Open the demo page in a browser.
  * Click the captcha checkbox.
  * When the image challenge appears, read the instruction and extract only the category word (for example: if the instruction says *“Select all images with cars”*, only **“cars”** should be kept).
  * Capture the captcha grid (3×3 or 4×4).
  * Split the grid into individual tile images.
  * Send each tile image and the category to a local server for checking.
  * Receive back `true` or `false` for each tile.
  * Click on the tiles that are marked as `true`.
  * Finally, click the verify button.

* **`server.py`**

  * Run a server locally on `localhost:8000`.
  * Provide an endpoint `/classify`.
  * The server should receive two things:

    1. The **tile image file**.
    2. The **category string**.
  * The server will calculate the **average pixel brightness** of the image.
  * It will return:

    * `true` if the average brightness is greater than **100**.
    * `false` otherwise.

---

### Notes

The main goal is not to “solve” Google’s captcha in the real world, but to show that you can:

* Automate browser actions.
* Read and interpret an image grid.
* Split one big image into smaller pieces.
* Communicate with a server endpoint.
* Combine everything into a working flow.

---

### Hints (How the Captcha Grid Works)

These details explain how Google builds the image challenge. Understanding them will save time when designing the solution:

* The captcha grid (3×3 or 4×4) is not made of separate images. Instead, all tiles come from **one big image**.
* Each tile is just a cropped part of this big image.
* Which part of the big image is shown in each tile is controlled by style values such as `top: -100%` or `left: -200%`.
* These numbers are not percentages of the full image size. Instead, they are **steps in the grid**:

  * `0%` → first row/column.
  * `-100%` → second row/column.
  * `-200%` → third row/column.
* Both rows and columns use these values, which means you can figure out the exact **row and column index** of each tile and crop it correctly.

---

### Assumptions

If any information is missing or unclear, you can make reasonable assumptions as long as they align with the overall problem. For example, you may assume where to store files, how to name them, or the exact threshold value for brightness classification.

---

✅ This keeps the task clear, structured, and professional while still being easy to follow.

Would you like me to also **shorten this into a 1-minute spoken summary** that you could use if the interviewer asks you to quickly explain the task without reading the whole description?

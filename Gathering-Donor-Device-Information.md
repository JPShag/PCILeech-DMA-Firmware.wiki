Accurate device emulation hinges on meticulously extracting and replicating critical information from the donor device. This comprehensive data collection enables your FPGA to faithfully mimic the target hardware's PCIe configuration and behavior, ensuring compatibility and functionality when interfacing with the host system.

---
[[Requirements]] | [[Initial Firmware Customization]]
---

## 5.1 Using Arbor for PCIe Device Scanning

**Arbor** is a robust and user-friendly tool designed for in-depth scanning of PCIe devices. It provides detailed insights into the configuration space of connected hardware, making it an invaluable resource for extracting the necessary information for device emulation.

### 5.1.1 Install Arbor

To begin utilizing Arbor for device scanning, you must first install the software on your system.

**Steps:**

1.  **Visit the Arbor Download Page:**
    * Navigate to the official MindShare website ([https://www.mindshare.com/](https://www.mindshare.com/)) using your preferred web browser. You'll need to find their "Software" or "Downloads" section to locate Arbor.
    * Ensure you are accessing the site directly to avoid any malicious redirects.
2.  **Create an Account (if required):**
    * Arbor may require you to create a user account to access the download links.
    * Provide the necessary information, such as your name, email address, and organization.
    * Verify your email if prompted, to activate your account.
3.  **Download Arbor:**
    * Once logged in, locate the download section for Arbor.
    * Select the version compatible with your operating system (e.g., Windows 10/11 64-bit).
    * Click the **Download** button and save the installer to a known location on your computer.
4.  **Install Arbor:**
    * Locate the downloaded installer file (e.g., `ArborSetup.exe`).
    * Right-click the installer and select **Run as administrator** to ensure it has the necessary permissions.
    * Follow the on-screen instructions to complete the installation process.
        * Accept the license agreement.
        * Choose the installation directory.
        * Opt to create desktop shortcuts if desired.
5.  **Verify Installation:**
    * Upon completion, ensure that Arbor is listed in your Start Menu or on your desktop.
    * Launch Arbor to confirm it opens without errors.

### 5.1.2 Scan PCIe Devices

With Arbor installed, you can proceed to scan your system for connected PCIe devices.

**Steps:**

1.  **Launch Arbor:**
    * Double-click the Arbor icon on your desktop or find it via the Start Menu.
    * If prompted by User Account Control (UAC), allow the application to make changes to your device.
2.  **Navigate to the Local System Tab:**
    * In the Arbor interface, locate the navigation pane or tabs.
    * Click on **Local System** to access tools for scanning the local machine.
3.  **Scan for PCIe Devices:**
    * Look for a **Scan** or **Rescan** button, typically located at the top or bottom of the interface.
    * Click **Scan/Rescan** to initiate the detection process.
    * Wait for the scanning process to complete; this may take a few moments depending on the number of devices connected.
4.  **Review Detected Devices:**
    * Once the scan is complete, Arbor will display a list of all detected PCIe devices.
    * The devices are usually listed with their names, device IDs, and other identifying information.

### 5.1.3 Identify the Donor Device

Identifying the correct donor device is crucial for accurate emulation.

**Steps:**

1.  **Locate Your Donor Device in the List:**
    * Scroll through the list of devices detected by Arbor.
    * Look for the device matching the make and model of your donor hardware.
    * Devices may be listed by their vendor names, device types, or function.
2.  **Verify Device Details:**
    * Click on the device to select it.
    * Confirm that the **Device ID** and **Vendor ID** match those of your donor device.
        * **Tip:** These IDs are typically found in the device's documentation or on the manufacturer's website. For common devices, a quick web search for "\[Device Name] Vendor ID Device ID" often yields results.
3.  **View Detailed Configuration:**
    * With the device selected, find and click on an option like **View Details** or **Properties**.
    * This will open a detailed view showing the device's configuration space and capabilities.
4.  **Cross-Reference with Physical Hardware:**
    * If multiple similar devices are listed, cross-reference the **Slot Number** or **Bus Address** with the physical slot where the donor device is installed. This helps confirm you're analyzing the correct hardware.

### 5.1.4 Capture Device Data

Extracting detailed information from the donor device is essential for accurate emulation.

**Information to Extract:**

* **Device ID (0xXXXX):** A 16-bit identifier unique to the device model.
* **Vendor ID (0xYYYY):** A 16-bit identifier assigned to the manufacturer.
* **Subsystem ID (0xZZZZ):** Identifies the specific subsystem or variant (e.g., a specific model within a product line).
* **Subsystem Vendor ID (0xWWWW):** Identifies the vendor of the subsystem (often the same as the main Vendor ID, but can differ for OEM versions).
* **Revision ID (0xRR):** Indicates the hardware revision level of the device.
* **Class Code (0xCCCCCC):** A 24-bit code that defines the primary function/type of device (e.g., `0x020000` for Ethernet Controller, `0x010802` for NVMe controller). This helps the OS load generic drivers.
* **Base Address Registers (BARs):**
    * Registers defining the memory or I/O address regions the device uses.
    * Includes BAR0 through BAR5, each potentially 32 or 64 bits. For each BAR, note its **Type (Memory or I/O)**, **Bit Width (32-bit or 64-bit)**, **Size (e.g., 256 MB, 4KB)**, and **Prefetchable Status (Yes/No)**. This is crucial for memory mapping.
* **Capabilities:** Lists supported features and their configurations, often found in a linked list structure within the configuration space. Examples include:
    * **PCIe Capability Structure**: PCIe Link Speed (e.g., Gen2, Gen3), Link Width (e.g., x1, x4), Max Payload Size, Max Read Request Size.
    * **MSI/MSI-X Capability Structure**: Information on Message Signaled Interrupts, including the number of vectors supported.
    * **Power Management Capability Structure**: Supported power states (D0, D1, D2, D3hot, D3cold).
* **Device Serial Number (DSN):** A 64-bit unique identifier, if the device supports it (found in the "Device Serial Number" Extended Capability). Not all devices implement this.

**Steps:**

1.  **Navigate to the PCI Config Tab:**
    * Within the device's detailed view, find and select the **PCI Config** or **Configuration Space** tab. This typically presents a decoded view of the raw configuration space registers.
2.  **Record Relevant Details:**
    * Carefully document each of the required fields listed above.
    * Use screenshots or copy the values into a text file, a dedicated spreadsheet, or a structured documentation format for accuracy.
    * Ensure hexadecimal values are noted correctly, including the `0x` prefix if used.
3.  **Expand Capability Lists:**
    * Look for sections labeled **Capabilities** or **Advanced Features**. These are often clickable or expandable to reveal sub-sections.
    * Document each capability present and its relevant parameters (e.g., MSI message control, power state flags, current/max PCIe link settings).
4.  **Examine BARs in Detail:**
    * Within the Configuration Space, locate the entries for BAR0 through BAR5.
    * For each active BAR, note its allocated size, whether it's Memory-mapped or I/O, its bit width (32-bit or 64-bit), and if it's prefetchable. This information is often presented clearly in Arbor's GUI.
5.  **Save the Data for Reference:**
    * Compile all the extracted information into a well-organized document (e.g., a Markdown file, a `.txt` file, or an Excel spreadsheet).
    * Label each section clearly for easy reference during firmware customization.

---

## 5.2 Extracting and Recording Device Attributes

After capturing the data, it's crucial to understand the significance of each attribute and ensure they've been accurately documented for successful emulation.

**Ensure You Have Accurately Recorded the Following:**

1.  **Device ID:**
    * **Purpose:** Uniquely identifies the specific model of the PCIe device.
    * **Usage in Emulation:** Essential for the host Operating System (OS) to correctly identify the emulated device and, crucially, to attempt to load the appropriate device driver.
2.  **Vendor ID:**
    * **Purpose:** Identifies the manufacturer of the PCIe device.
    * **Usage in Emulation:** Used in conjunction with the Device ID to form a unique identifier (`VendorID:DeviceID`) that the OS uses to match the device to its corresponding driver.
3.  **Subsystem ID and Subsystem Vendor ID:**
    * **Purpose:** These optional IDs allow for differentiation between variants of a device from the same vendor, or for OEM-specific versions where the main Vendor/Device ID might be generic.
    * **Usage in Emulation:** Important for emulating devices with multiple configurations or those supplied by an OEM, as the driver might specifically look for these values.
4.  **Revision ID:**
    * **Purpose:** Indicates the hardware revision level of the device.
    * **Usage in Emulation:** Helps in identifying specific hardware versions that might require different drivers, firmware, or possess subtle behavioral differences.
5.  **Class Code:**
    * **Purpose:** A 24-bit code that categorizes the device's general function (e.g., `0x020000` for an Ethernet controller, `0x010802` for an NVMe controller, `0x0C0300` for a USB host controller). It's composed of a Base Class, Sub-Class, and Programming Interface.
    * **Usage in Emulation:** Allows the OS to understand the device's general function and load a generic class driver if a specific vendor driver isn't found. This is crucial for initial device recognition.
6.  **Base Address Registers (BARs):**
    * **Purpose:** Define the memory-mapped or I/O port address regions that the device uses for registers, internal buffers, or configuration space extensions. The host OS allocates physical addresses to these BARs during enumeration.
    * **Usage in Emulation:** Critical for mapping the emulated device's internal memory and registers into the host system's address space. The size, type (Memory/I/O, 32/64-bit), and prefetchability status of each BAR must be precisely matched to the donor device.
7.  **Capabilities:**
    * **Purpose:** Lists the advanced features the device supports, such as advanced error reporting, power management, MSI/MSI-X, PCIe Advanced Capabilities (e.g., AER, VC/PF), etc. Each capability is defined by a structure with its own registers.
    * **Usage in Emulation:** Essential for accurately replicating how the donor device advertises its features and how the host system interacts with these features (e.g., interrupt delivery mechanisms, power state transitions, error reporting).
8.  **Device Serial Number (DSN):**
    * **Purpose:** A unique 64-bit identifier for the device, typically an optional extended capability.
    * **Usage in Emulation:** While optional, some drivers or management applications might specifically query and rely on the DSN for identification, licensing, or security checks. Emulating this accurately can prevent detection of your device as a generic or modified peripheral.

**Best Practices for Data Collection:**

* **Organize the Data:** Create a structured document or spreadsheet. Use clear headings and subheadings for each attribute. A template can be beneficial.
* **Include Units and Formats:** Always indicate units for sizes (e.g., MB, KB) and use consistent formatting for hexadecimal values (e.g., `0x1234`, `16'h1234`).
* **Cross-Reference with Specifications (If Possible):** If available, consult the donor device's datasheet or publicly available specifications to verify values. This can help identify any discrepancies or unusual configurations not immediately obvious from a raw scan.
* **Secure the Data:** Store the collected information securely. Be mindful that this data might contain proprietary or sensitive information.
* **Understand "What's Missing":** Specialized tools like Arbor are excellent, but they may not capture every single nuance of complex, highly proprietary devices (e.g., specific vendor-defined registers outside standard configuration space). For advanced emulation, you might need to combine this information with reverse engineering of the donor device's drivers.

---
[[Requirements]] | [[Initial Firmware Customization]]
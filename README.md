
Mini Digital Diary –

Your Personal Console Organizer Mini Digital Diary is a lightweight, secure C++ application designed for the Windows console.
It serves as a unified hub for managing multi-line notes, tracking to-do lists, and organizing contacts—all while maintaining data persistence through local file storage.

📖 Project Overview

Developed as a university project, this application focuses on simplicity, efficiency, and local privacy. 

It provides a distraction-free environment for users to organize their daily digital life without needing complex software or internet connectivity.
The ProblemUsers often juggle multiple apps for quick notes, checklists, and contact storage. 
This project consolidates these features into a single, low-resource console tool that works instantly on any Windows machine.

🚀 Key Features:

🔐User Authentication: Secure access using a unique username and secret key system.
📝 Multi-line Notes: Support for long-form diary entries. Users can type multiple lines and terminate input using the ~ symbol.
✅ Task Manager: Add tasks, toggle completion status (Done/Pending), and delete tasks individually.
📞 Contact Manager: A structured directory to store names and phone numbers in a clean, tabular format.
🕒 Auto-Timestamps: Every note, task, and contact is automatically tagged with a dd/mm/yyyy hh:mm timestamp using the ctime library.
🌈 ANSI Color UI: A visually categorized interface using color coding (Cyan for contacts, Yellow for tasks, etc.) for better readability.
💾 Permanent Storage: Uses .txt files to ensure all data is saved automatically and persists after closing the program.
🧠 Technical HighlightsLanguage: C++File Handling: Implements ifstream and ofstream for reading/writing persistent data.

Data Structures: Utilizes structs for object modeling and unordered_map for O(1) user credential lookups.

Console API: Uses windows.h to enable VIRTUAL_TERMINAL_PROCESSING, allowing modern ANSI colors in the legacy Windows console.
Algorithm: Implements basic CRUD (Create, Read, Update, Delete) operations with manual array management.

📂 File Structure:
FilePurposemain.cppCore 
source code containing all logic and UI.

users.txtStores encrypted-style username and key pairs.

notes.txtStores diary entries with special separators (~ and ---).

tasks.txtStores task descriptions and completion flags.

contacts.txtStores contact information in a block format.


🛠 Compilation and Set up:
This project is designed specifically for the Windows Console.
Compiler: Use a C++11 (or higher) compatible compiler like MinGW or MSVC.

Command:Bashg++ main.cpp -o DigitalDiary.exe
Run:Bash./DigitalDiary.exe
📝 Sample Console FlowPlaintext MINI DIGITAL DIARY LOGIN   

Enter your name: sakshi
New user! Set secret key: 1234
Registered successfully!

=== MINI DIGITAL DIARY ===

        MAIN MENU 
        1. Notes
        2. Tasks
        3. Contacts
        0. Exit
        Choose: 2

        -- TASKS -- 
        1. Add Task
        2. View Tasks
        3. Toggle/Delete Task
        0. Back
        Choose: 1
        Enter task description: Finish C++ Project
        Task added at 04/01/2026 22:45

⚠️ Limitations & Future Scope Current Limit:
Maximum of 140 entries per category (Notes/Tasks/Contacts) due to static array sizing.
Security: Data is stored in plain text; 
future versions could implement Base64 or AES encryption.
Platform: Limited to Windows due to GetStdHandle and console mode dependencies.
Future Enhancement: Implementation of dynamic memory (vectors) and a search filter by date.

👥 Author:Sakshi📄

License:
This project is licensed under the MIT License - suitable for educational and personal portfolio use.
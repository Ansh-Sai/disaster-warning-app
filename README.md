# disaster-warning-app

Disaster Response Web Portal - Frontend

This project contains the frontend components for a simple but effective Disaster Response Web Portal. It provides a user-friendly interface for the public to report emergencies and access critical information.
📄 Project Description

The goal of this project is to create a clear and accessible starting point for a disaster reporting system. It consists of two main pages:

    A modern, informative Home Page that serves as the main landing area.

    A detailed Disaster Report Form where users can submit information about an ongoing incident.

The interface is designed to be clean, responsive, and easy to navigate, ensuring that users can report emergencies quickly, even under stress.
✨ Key Features

    Modern Landing Page: A visually appealing and professional home page (index.html) to welcome users.

    Detailed Reporting Form: A comprehensive form (2.html) to capture essential details of an incident, including name, location, disaster type, and a status message.

    Emergency Contacts: A toggleable section on the report form that displays a list of crucial emergency numbers (e.g., Police, Fire, Ambulance).

    Fully Responsive: The layout adapts seamlessly to all screen sizes, from mobile phones to desktops.

    Self-Contained: The pages use standard HTML, CSS, and vanilla JavaScript, with no external frameworks like Tailwind or Bootstrap, making them lightweight and easy to manage.

    User-Friendly Interface: Clean design and clear instructions to guide the user through the reporting process.

🗂️ File Structure

This frontend portion of the project includes the following key files:

    index.html: The main landing page of the portal. It provides a brief description and a clear call-to-action button that directs users to the report form.

    2.html: The page containing the disaster report form. Users fill out this form to submit an incident report. It also includes the logic to show and hide emergency contact numbers.

🚀 Getting Started

To view and use these files, you only need a web browser.

    Download the Files: Make sure you have both index.html and 2.html saved in the same folder.

    Open in Browser: Open the index.html file in your preferred web browser (like Chrome, Firefox, or Edge).

    Navigate: You can now navigate between the home page and the report form.

Note on Backend Functionality

These files constitute the frontend only. The "Submit Report" button is configured to send its data to a submit.php file. For the form to successfully save data, you will need a backend environment with PHP and a database set up.
🛠️ How to Use

    Visit the Home Page: Start by opening index.html. You will see the main portal page.

    Report an Emergency: Click the "Report an Emergency" button to navigate to the report.html page.

    Fill the Form: Complete all the fields in the form:

        Your Name

        Location of Incident

        Disaster Type (from the dropdown)

        Status / Message

    View Emergency Numbers: If needed, click the "Show Emergency Numbers" button to display a list of contacts. Click it again to hide them.

    Submit: Click the "Submit Report" button to send the information.

💻 Technologies Used

    HTML5: For the structure and content of the web pages.

    CSS3: For all styling, layout, and responsiveness.

        Google Fonts: Uses the 'Inter' font for a clean, modern look.

    Vanilla JavaScript: For the interactive "Show/Hide Emergency Numbers" functionality on the report form.

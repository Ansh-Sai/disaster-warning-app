# Disaster Warning App

A responsive Disaster Response Web Portal frontend that allows users to access emergency information and submit reports about ongoing disasters.

## Project Overview

The Disaster Response Web Portal is designed to provide a simple and accessible interface for reporting emergencies. It consists of two main pages:

- **Home Page:** A landing page introducing the portal and providing access to the disaster reporting form.
- **Disaster Report Form:** A form that allows users to submit details about an ongoing incident.

The interface focuses on simplicity, accessibility, and ease of navigation to help users report emergencies quickly.

## Features

- **Responsive Landing Page:** A clean and informative homepage with a call-to-action button for reporting emergencies.
- **Disaster Reporting Form:** Collects essential incident details, including name, location, disaster type, and status or description.
- **Emergency Contacts:** Toggleable section displaying important emergency contact numbers, including Police, Fire, and Ambulance services.
- **Responsive Design:** Adapts to different screen sizes, including mobile devices, tablets, and desktops.
- **Interactive Elements:** Uses JavaScript to handle form interactions and show or hide emergency contact information.
- **Lightweight Implementation:** Built using standard HTML, CSS, and vanilla JavaScript without external frontend frameworks.

## Project Structure

```text
disaster-warning-app/
│
├── index.html    # Main landing page
├── 2.html        # Disaster reporting form
└── README.md     # Project documentation
```

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Styling, layout, and responsive design |
| JavaScript | Interactive elements and form functionality |
| Google Fonts (Inter) | Typography |

## Getting Started

The project runs directly in a web browser and does not require any frontend framework or package installation.

1. Clone the repository:

   ```bash
   git clone https://github.com/Ansh-Sai/disaster-warning-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd disaster-warning-app
   ```

3. Open `index.html` in your preferred web browser.

4. Use the **Report an Emergency** button to navigate to the reporting form.

## How to Use

1. Open the homepage (`index.html`).
2. Click the **Report an Emergency** button.
3. Fill in the incident details:
   - Your Name
   - Location of Incident
   - Disaster Type
   - Status / Message
4. Use the emergency contacts toggle to view important emergency numbers.
5. Click **Submit Report** to submit the incident information.

## Backend Integration

This repository currently contains only the frontend implementation.

The report form is configured to submit data to a `submit.php` endpoint. To enable actual report submission and data storage, a backend environment with PHP and a connected database must be configured.

**Note:** Without the backend implementation, the report submission functionality will not persist incident data.

## Future Improvements

- Implement a backend for processing and storing disaster reports.
- Integrate a database for managing submitted incidents.
- Add real-time emergency alerts and notifications.
- Improve location-based incident reporting.

## License

This project is available for educational and demonstration purposes.

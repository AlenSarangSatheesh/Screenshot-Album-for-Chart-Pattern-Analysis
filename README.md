# Screenshot Album for Chart Pattern Analysis

This is a web-based tool to organize trading screenshots (e.g., from TradingView) into a weekly calendar format. It integrates with Google Drive to store images and associated notes.

## Features

- **Weekly Calendar View**: Organize your charts by day of the week.
- **Google Drive Integration**: Automatically saves images to a "TradingViewScreenshots" folder in your Google Drive.
- **Multiple Symbols**: Support for Nifty, BankNifty, and other symbols.
- **Notes**: Add notes to any screenshot.
- **Drag & Drop / Clipboard**: Support for pasting images directly (Ctrl+V).
- **Responsive Design**: Works on various screen sizes.

## Setup

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/AlenSarangSatheesh/Screenshot-Album-for-Chart-Pattern-Analysis.git
    ```

2.  **Configuration**:
    Open `index.html` and find the configuration section at the top of the script:

    ```javascript
    const CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID';
    const API_KEY = 'YOUR_GOOGLE_API_KEY';
    ```

    You need to generate your own Google API Key and OAuth 2.0 Client ID from the [Google Cloud Console](https://console.cloud.google.com/).

    - Enable the **Google Drive API**.
    - Create an **OAuth 2.0 Client ID** for a Web Application.
    - Add your authorized origins (e.g., `http://localhost:5500` if using Live Server).
    - Create an **API Key**.

3.  **Run**:
    Open `index.html` in a web browser. You may need to serve it using a local server (like the "Live Server" extension in VS Code) for Google OAuth to work correctly due to browser security restrictions on `file://` protocols.

## Usage

1.  **Sign In**: Click the "Sign in with Google" button.
2.  **Add Row**: Click "Add Row" to start a new week or trade sequence.
3.  **Upload**: Click a slot to upload an image, or paste an image from your clipboard.
4.  **Notes**: Click the "Note" icon to add comments.

## License

MIT

# Text to Speech Converter

A simple web-based Text to Speech converter application that allows users to convert entered text into spoken audio using the browser's built-in speech synthesis capabilities.

## Features

- **Text Input**: Enter any text in the textarea to convert to speech
- **Real-time Conversion**: Click the "Play Sound" button to hear the text spoken aloud
- **Error Handling**: Displays helpful error messages for empty input
- **Responsive Design**: Clean, modern UI that works on different screen sizes
- **Browser Native**: Uses the Web Speech API, no external dependencies required

## How to Use

1. Open `index.html` in your web browser
2. Enter the text you want to convert to speech in the textarea
3. Click the "Play Sound" button
4. The text will be spoken aloud through your device's speakers

## Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling and responsive design
- **JavaScript**: Speech synthesis functionality using Web Speech API

## Browser Support

This application uses the Web Speech API, which is supported in:
- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge

## Requirements

- A modern web browser with Web Speech API support
- Internet connection (for loading fonts from Google Fonts)

## File Structure

```
├── index.html      # Main HTML file
├── style.css       # CSS styling
├── index.js        # JavaScript functionality
└── README.md       # This file
```

## Customization

You can customize the speech by modifying the `SpeechSynthesisUtterance` object in `index.js`. Available options include:
- Voice selection
- Speech rate
- Pitch
- Volume

## License

This project is open source and available under the MIT License.

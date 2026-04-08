# MLB Analyzer Setup Instructions

## Installation Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/<YOUR_GITHUB_USERNAME>/MLB-analyzer-.git
   cd MLB-analyzer-
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration
- Create a `.env` file in the root directory of the project and add the following environment variables:
  ```
  API_KEY=your_api_key_here
  OTHER_ENV_VARIABLE=value
  ```   
Replace `your_api_key_here` with your actual API key and set other necessary environment variables.

## Running the Server
To run the server, execute:
```bash
python app.py
```

## Using the MLB HR Predictor Tool
The MLB HR Predictor tool can be accessed once the server is running. Visit the following URL in your browser:
```
http://localhost:5000/predictor
```

## Security Warning
Please make sure **not to commit your API keys or other sensitive information** into the repository. Use the `.gitignore` file to avoid tracking the `.env` file or any other files containing sensitive data.
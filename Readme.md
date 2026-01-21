Natural Language Shell (NL-Shell)

This utility intercepts commands that Bash doesn't recognize (like English sentences) and routes them to Gemini to convert them into functional Bash commands or pipes.

1. The Script

Copy the code below into a file named ~/.nl-shell.sh.

#!/bin/bash

# --- Configuration ---
# The API Key will be handled by the environment or you can export it:
# export GEMINI_API_KEY="your_key_here"

command_not_found_handle() {
    local query="$*"
    local api_key="${GEMINI_API_KEY:-""}"

    if [[ -z "$api_key" ]]; then
        echo -e "\033[0;31mError: GEMINI_API_KEY is not set.\033[0m"
        echo "Please run: export GEMINI_API_KEY='your_api_key'"
        return 127
    fi

    echo -e "\033[0;36mConverting to Bash...\033[0m"

    # --- LLM Call with Exponential Backoff ---
    local max_retries=5
    local retry_count=0
    local wait_time=1
    local response=""

    # System prompt to ensure we only get the raw command back
    local system_prompt="You are a Bash terminal assistant. The user will provide a request in English. 
    You must return ONLY the valid one-liner Bash command or pipe that accomplishes the task. 
    Do not include markdown code blocks, explanations, or warnings. 
    If the request is impossible, return 'ERROR: Could not translate'."

    local payload=$(cat <<EOF
{
  "contents": [{ "parts": [{ "text": "$query" }] }],
  "systemInstruction": { "parts": [{ "text": "$system_prompt" }] }
}
EOF
)

    while [ $retry_count -lt $max_retries ]; do
        response=$(curl -s -X POST "[https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=$](https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=$){api_key}" \
            -H "Content-Type: application/json" \
            -d "$payload")

        # Extract text from Gemini response using jq (requires 'jq' installed)
        local suggestion=$(echo "$response" | jq -r '.candidates[0].content.parts[0].text // empty' | xargs)

        if [[ -n "$suggestion" && "$suggestion" != "null" ]]; then
            break
        fi

        # Backoff logic
        sleep $wait_time
        wait_time=$((wait_time * 2))
        retry_count=$((retry_count + 1))
    done

    if [[ -z "$suggestion" || "$suggestion" == "ERROR:"* ]]; then
        echo -e "\033[0;31mFailed to translate sentence to Bash.\033[0m"
        return 127
    fi

    # --- Confirmation and Execution ---
    echo -e "\033[1;33m▶ Suggested Command:\033[0m \033[1;37m$suggestion\033[0m"
    echo -ne "\033[0;32mExecute this command? [y/N]: \033[0m"
    read -r confirm

    if [[ "$confirm" =~ ^[Yy]$ ]]; then
        # Save to history so you can arrow-up to it later
        history -s "$suggestion"
        eval "$suggestion"
    else
        echo "Aborted."
    fi
}


2. Installation

Install jq: This script uses jq to parse the JSON from the API.

Ubuntu/Debian: sudo apt install jq

macOS: brew install jq

Add to Bashrc:
Append the following to your ~/.bashrc file:

source ~/.nl-shell.sh
export GEMINI_API_KEY="YOUR_ACTUAL_API_KEY"


Reload:

source ~/.bashrc


3. How to use it

Just type what you want to do directly into your terminal as if it were a command:

$ list all files larger than 100mb sorted by size
Converting to Bash...
▶ Suggested Command: find . -type f -size +100M -exec ls -lh {} + | sort -rh -k5
Execute this command? [y/N]: y


Security Notes

The Guardrail: The script will always ask for your confirmation (y/n) before executing. This is vital because LLMs can occasionally suggest destructive commands.

History: If you accept a command, it is added to your bash history (history -s), allowing you to use the Up-Arrow to see the actual syntax for next time.

### Test Locally

1. install Docker engine
2. npm install
3. modify the file .dev.vars with your Anthropic API key
4. npm run dev
5. wait for a few minutes for the application to start up
6. curl -X POST http://localhost:8787/execute -H "Content-Type: application/json" -d '{"question": "What is the 100th Fibonacci number?"}'

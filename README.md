# From a Google Sheets keyword to a WordPress post

I built this n8n workflow to automate the repetitive steps of publishing a blog post. It reads a keyword from Google Sheets, uses OpenRouter to generate a title and article, processes the JSON response, updates Google Sheets and saves a draft in WordPress.

[View the exported workflow](./n8n-ai-blog-workflow-sanitized.json)

## Example

For a keyword like **how to water basil**, the workflow generates a title and article, updates the sheet and creates a WordPress draft. The generated text varies on each run.

## Try it locally

1. Start n8n locally or with Docker and import `n8n-ai-blog-workflow-sanitized.json`.
2. Keep the workflow inactive while you configure your Google Sheets, OpenRouter and WordPress connections. Configure both HTTP Request nodes with your own OpenRouter authorization through n8n credentials. Check the sheet references, column names and WordPress URL.
3. Use a test sheet with one keyword and a staging WordPress site. Confirm the post status is still set to draft before testing.
4. Run the workflow manually. Inspect the generated JSON, check the draft in WordPress and confirm that the correct sheet row was updated.

The workflow starts manually and can make paid API calls. Review the draft before publishing.

## Ideas for improvement

- Check for an existing WordPress post ID before retrying a partially completed run.
- Validate the generated JSON before sending it to WordPress.
- Write the resulting draft URL back to the sheet.

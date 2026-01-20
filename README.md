# Ceník - Electrical Services Price List

A minimal static website for hosting an HTML price list of electrical services on GitHub Pages.

## 🌐 Live Website

Once deployed, the website will be available at: `https://blind-xd.github.io/cenik/`

## 📁 Project Structure

```
cenik/
├── index.html    # Main HTML file containing the price list
└── README.md     # This file
```

## 🚀 Quick Start

### Enabling GitHub Pages

1. Go to your repository settings on GitHub
2. Navigate to the "Pages" section
3. Under "Source", select the branch you want to deploy (usually `main` or `master`)
4. Select the root folder (`/`) as the source directory
5. Click "Save"
6. Your site will be published at `https://blind-xd.github.io/cenik/`

### Replacing the Placeholder with Your Python-Generated HTML

The current `index.html` is a placeholder. To replace it with your own price list:

#### Method 1: Direct File Replacement

1. Generate your HTML price list using Python:
   ```python
   # Example Python script to generate price list
   html_content = """
   <!DOCTYPE html>
   <html lang="cs">
   <head>
       <meta charset="UTF-8">
       <title>Ceník Elektro</title>
   </head>
   <body>
       <h1>Ceník Elektro</h1>
       <!-- Your price list content here -->
   </body>
   </html>
   """
   
   with open('index.html', 'w', encoding='utf-8') as f:
       f.write(html_content)
   ```

2. Replace the `index.html` file in this repository with your generated file
3. Commit and push the changes:
   ```bash
   git add index.html
   git commit -m "Update price list"
   git push
   ```

#### Method 2: Using Python Script to Update Repository

1. Clone this repository:
   ```bash
   git clone https://github.com/Blind-xD/cenik.git
   cd cenik
   ```

2. Run your Python script to generate the HTML:
   ```bash
   python generate_price_list.py
   ```

3. Commit and push the updated `index.html`:
   ```bash
   git add index.html
   git commit -m "Update price list with new data"
   git push
   ```

## 📝 Tips for Creating Your HTML Price List

- Keep the HTML structure simple and semantic
- Use responsive design (viewport meta tag) for mobile devices
- Include appropriate meta tags for SEO
- Use Czech language (`lang="cs"`) if the content is in Czech
- Consider adding a last-updated timestamp
- Use tables or lists for organizing price information

## 🔄 Updating the Price List

Whenever you need to update the price list:

1. Regenerate the HTML using your Python script
2. Replace the `index.html` file
3. Commit and push to GitHub
4. GitHub Pages will automatically update the website within a few minutes

## 📄 License

This project is open source and available for personal use.
# SSF Vision — Solid State Fermentation Analyzer

A browser-based tool designed to automate the analysis of flask images from Solid State Fermentation (SSF) experiments.

## Features

- **AI-Powered Image Analysis** — Upload an image of your fermentation flask; the application uses an AI model (Claude Sonnet) to analyze mycelial coverage, growth stage, contamination risk, sporulation, and other critical metrics.
- **Experimental Parameter Configuration** — Specify key parameters, including:
    - Fungal / Microbial Species (supports a comprehensive list of Aspergillus, Trichoderma, Rhizopus, Penicillium, Bacteria, and Yeast)
    - Substrate / Carbon Source (supports various agro-industrial waste and standard substrates)
    - Incubation Time
    - Moisture and Temperature Levels
    - Specific Analysis Focus Areas
- **Comprehensive Results Dashboard** — View a detailed scientific report with key metrics, growth stage progression, overall health score, detailed observations, actionable recommendations, and expected products and optimization strategies.
- **Client-Side Image Processing** — Image preprocessing is handled in the browser; images are sent as Base64 strings to the AI API, and no data is permanently stored.
- **Drag & Drop Upload** — Easily upload single or multiple images using a user-friendly drag-and-drop zone.
- **Interactive Previews** — View previews of uploaded images and select the specific image for analysis.
- **Zero Configuration (Optional)** — The application is structured to work with a backend API (like Anthropic's). You will need to provide the necessary API endpoint and keys in the `analyzeFermentation` function within the script.

## Project Structure

- `ssf-analyzer.html` — The single file containing all HTML, CSS, and JavaScript.

## Deployment (GitHub Pages)

1. Push the `ssf-analyzer.html` file to your GitHub repository.
2. Go to repository **Settings** -> **Pages**.
3. Under **Source**, select `Deploy from a branch` and choose `/ (root)` for the folder.
4. Click **Save**. Your site will be live at `https://[your-username].github.io/[repo-name]/ssf-analyzer.html` in a few minutes.

## Local Development

Run the file locally using any simple HTTP server. For example, using Python:

```bash
# Python 3
python -m http.server 8080

# Algorand Energy Dashboard

A dashboard for monitoring Algorand network statistics, energy consumption, and environmental impact metrics.

## Local Development

### Prerequisites

- Node.js 20+
- npm

### Setup

**1. Install dependencies:**

```bash
# Install fetcher dependencies
cd fetcher
npm install

# Install dashboard dependencies
cd ../dashboard
npm install
```

**2. Fetch data:**

The Nodely panel API needs an access token from Nodely. Put it in `NODELY_TOKEN`:

```bash
cd fetcher
export NODELY_TOKEN=<your-token>
npm run fetch
```

**3. Start the dashboard:**

```bash
cd dashboard
npm run dev
```

The dashboard will be available at `http://localhost:5173`.

## Deployment

### GitHub Pages

**Setup:**

1. Enable GitHub Pages in your repository:
   - Go to Settings → Pages
   - Under "Build and deployment", set **Source** to "GitHub Actions"

2. Add the Nodely access token as a repository secret:
   - Go to Settings → Secrets and variables → Actions
   - Click **New repository secret**, name it `NODELY_TOKEN`, and paste the token

3. The workflow will automatically:
   - Run daily at 2 AM UTC to fetch fresh data
   - Deploy when you push changes to `dashboard/**`
   - Can be manually triggered from the Actions tab

4. Your site will be available at `https://<your-username>.github.io/<repository-name>/`

## Acknowledgments

- Nodely for network data
- Our World in Data for carbon intensity data

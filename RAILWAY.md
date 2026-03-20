# Deploy on Railway (GitHub)

1. **New project** → **Deploy from GitHub** → pick this repo.
2. Railway runs **Nixpacks**, installs dependencies, and runs **`npm start`** (see `railway.toml`).
3. **Custom domain** (optional): Railway → Networking → follow the CNAME / target instructions.

No environment variables are required for this app.

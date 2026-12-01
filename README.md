# Callie

Callie is a web application that helps you stay connected with friends and loved ones through scheduled check-ins and friendly reminders.

<div align="center">
  <div style="display: flex; gap: 20px;">
    <img src="https://pbs.twimg.com/media/GeS8hOYW8AA7wsF?format=jpg&name=4096x4096" alt="Callie Calendar View" width="49%" style="object-fit: cover;"/>
    <img src="https://pbs.twimg.com/media/GeS8xNCXgAAoTgQ?format=jpg&name=4096x4096" alt="Callie Mobile View" width="49%" style="object-fit: cover;"/>
  </div>
</div>

## Try it out

Visit [callie.manuelalferez.com](https://callie.manuelalferez.com) to start using the app.

## Features

- **Smart Scheduling**:

  - Close friends get reminders every 1-3 days
  - Regular friends get reminders every 3-7 days

- **Friend Management**:

  - Add new friends with customizable status (Close/Regular)
  - Toggle between Close and Regular friend status
  - Remove friends from your list

- **Calendar View**:

  - Monthly calendar display of upcoming calls
  - Drag and drop friends to reschedule calls
  - Mark calls as completed
  - Mobile-friendly list view for smaller screens

- **Local Storage**:
  - All friend data is saved locally in your browser
  - No account or login required

## Development and deploy

Callie is a single static page (`public/index.html`) served by [Cloudflare Workers static assets](https://developers.cloudflare.com/workers/static-assets/) at `callie.manuelalferez.com`. It needs no environment variables, API keys or database.

```sh
npm install
npm run dev      # local preview at http://localhost:8787
```

Every push to `main` deploys through GitHub Actions (`.github/workflows/deploy.yml`, using the `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` repository secrets). To deploy by hand from an up-to-date `main`:

```sh
CLOUDFLARE_ACCOUNT_ID=ac40328696a5541f4af4d29417fe6542 npm run deploy
```

## License

This project is licensed under MIT-NC - see the [LICENSE.md](LICENSE.md) file for details. Commercial use is not permitted without explicit permission.

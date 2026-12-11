# Item lister

**Snap a product photo. Get a draft Square listing.**

![Item lister with a sample teapot photo: the original beside a cleaned-up studio version, and the drafted title and price below](docs/item-lister.jpg)

Listing a product is a small chore that never gets smaller. Photograph it, clean up the photo, think of a title, write a description, guess a price, then type it all into the right fields. Now do that for the whole shelf.

I built Item lister over a weekend to run that whole loop from one photo. You take the picture. It drafts the title, description and price, and waits for you to check them. Only then does it create the item in Square.

## What you get

- **Photo in.** Use your camera or upload a JPG or PNG.
- **A first draft.** A vision model looks at the photo and writes a title, a description and a suggested price.
- **You stay in charge.** Every field is editable, and nothing is created until you press publish.
- **Straight into Square.** The item and its photo land in your Square catalog, in a Square test (sandbox) account by default, so nothing goes live.

**About the white background.** The screenshot shows the product cut out and put on white. That step used [remove.bg](https://www.remove.bg/), which has since shut down its API, so Item lister now keeps your original photo. Swapping in another background remover is on the "Not done yet" list below.

## Who it's for

Square developers and tinkerers who want to see a photo-to-listing flow working end to end, or borrow pieces of it. It's a prototype that runs on your own machine with your own keys. It's a personal project, not a Square product.

## How it works

1. **Capture.** The React app takes a photo from your camera or a file.
2. **Draft.** OpenAI's `gpt-4o` reads the image and drafts the title, description and price.
3. **Review.** You edit anything that's off.
4. **Publish.** The server uploads the photo and creates the catalog item through the Square API.

## Run it

You need Node.js 18+, a [Square developer account](https://developer.squareup.com/) (a sandbox token is fine) and an [OpenAI API key](https://platform.openai.com/api-keys).

```bash
git clone https://github.com/abhiroopb/square-item-lister.git
cd square-item-lister
cd client && npm install
cd ../server && npm install
```

Create `server/.env`:

```env
PORT=3001
SQUARE_ACCESS_TOKEN=your_square_sandbox_token
SQUARE_ENVIRONMENT=sandbox
OPENAI_API_KEY=your_openai_api_key
```

You can also paste your Square token and OpenAI key into the app's settings instead. They're kept in the browser's local storage and sent with each request, so don't do that on a shared computer.

Then start both halves, with `./start.sh` or by hand:

```bash
# Terminal 1
cd server && npm run dev

# Terminal 2
cd client && npm run dev
```

Open <http://localhost:3000>. Browsers only allow camera access on `localhost` or HTTPS, so if the camera doesn't start on another address, upload a photo instead.

## Under the hood

- **Client:** React 18 and Vite, in `client/`.
- **Server:** Node, Express, Sharp and Multer, with the OpenAI and Square SDKs, in `server/`.
- **Endpoints:** `GET /api/health` checks the server is up. The rest cover upload, drafting and creating the listing, plus the old background step, which now hands back the original photo.
- **Not done yet:** a background remover to replace remove.bg, batch uploads, several photos per item, real web search for descriptions (the current lookup is a stub), and category detection.

[SETUP.md](SETUP.md) has troubleshooting, and [PROJECT.md](PROJECT.md) and [DEVELOPMENT.md](DEVELOPMENT.md) go deeper on the code.

The teapot in the screenshot is a public-domain photo from the Metropolitan Museum of Art, and the listing went to a developer sandbox.

## License

MIT

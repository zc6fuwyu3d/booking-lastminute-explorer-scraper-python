# Booking Lastminute Explorer - Python Web Scraper

## 🚀 Overview

A Python web scraper for extracting lastminute data from booking. Uses ScraperAPI to handle proxy rotation, CAPTCHAs, and browser automation.

## 🔧 Configuration

1. Get your API key from [ScraperAPI](https://scraperapi.enricho.io)
2. Copy `.env.example` to `.env`
3. Add your `SCRAPERAPI_KEY` to the `.env` file

## ✨ Features

- Extract lastminute data from booking
- Automated proxy rotation and CAPTCHA handling
- Export data to JSON/CSV formats
- Configurable rate limiting and retry logic
- Async/await with aiohttp

## 🛠️ Tech Stack

- Python 3.8+
- ScraperAPI for proxy management
- requests, beautifulsoup4
- python-dotenv

## 📦 Installation

```bash
# Clone the repository
git clone
cd booking-lastminute-explorer-python

# Install dependencies
pip install -r requirements.txt
```

## 📝 Usage

### Basic Example

```python

from scraper import Scraper
import asyncio

async def main():
    scraper = Scraper()
    try:
        data = await scraper.fetch('https://booking.com/example')
        print(data)
    except Exception as e:
        print(f'Error: {e}')

if __name__ == '__main__':
    asyncio.run(main())

```

### Advanced Configuration

```python

scraper = Scraper(
    timeout=30000,
    retries=3,
    country='US',
    render=True,
    premium=False
)

```

## 📊 Output Format

The scraper returns structured data in JSON format:

```json
{
    "success": true,
    "data": {
        "id": "example-id",
        "title": "Example lastminute",
        "platform": "booking",
        "scraped_at": "2024-01-01T00:00:00.000Z"
    }
}
```

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines before submitting a PR.

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details

## 🔗 Resources

- [ScraperAPI Documentation](https://scraperapi.enricho.io)
- [booking Website](https://booking.com)

## ⭐ Support

If this project helps you, please consider giving it a star!

---
Built with ❤️ using [ScraperAPI](https://scraperapi.enricho.io)
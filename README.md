# Immovlan.be Scraper
> Immovlan.be Scraper collects structured property listing data from one of Belgium’s leading real estate platforms.
> It helps professionals and researchers turn raw listings into actionable insights for market analysis, pricing trends, and investment decisions.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>immovlan-be-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed real estate listings including sales and rentals, prices, features, and agent contacts.
It solves the challenge of manually browsing and tracking large volumes of property data.
It is built for analysts, real estate professionals, investors, and data-driven home seekers.

### Belgian Property Market Data Collection
- Supports both sale and rental listings across Belgium
- Allows advanced filtering by price, location, size, and features
- Captures structured, analytics-ready property attributes
- Designed for scalable data collection and repeatable analysis

## Features
| Feature | Description |
|----------|-------------|
| Advanced Filtering | Filter by location, price range, property type, size, and energy rating. |
| Sale & Rental Support | Collect listings for properties for sale or rent. |
| Rich Property Details | Extract pricing, surfaces, rooms, energy data, and descriptions. |
| Geolocation Data | Includes latitude, longitude, and postal codes for mapping. |
| Agent Contact Info | Captures available contact names and phone numbers. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| url | Direct link to the property listing. |
| code | Unique listing identifier. |
| datePosted | Date the property was published. |
| postalCode | Postal code of the property. |
| latitude | Geographic latitude coordinate. |
| longitude | Geographic longitude coordinate. |
| addressLocality | City or locality name. |
| streetAddress | Street-level address when available. |
| description | Full property description text. |
| image | Main property image URL. |
| floorSizeValue | Livable surface size. |
| numberOfRooms | Total number of rooms. |
| numberOfBathroomsTotal | Number of bathrooms. |
| price | Listing price. |
| priceCurrency | Currency of the price. |
| energyConsumption | Energy performance rating. |
| contactName | Listing agent or contact person. |
| contactPhone | Contact phone number. |

---
## Example Output

    [
      {
        "url": "https://immovlan.be/en/detail/123456",
        "code": "123456",
        "datePosted": "2024-05-01",
        "postalCode": "1000",
        "latitude": 50.8503,
        "longitude": 4.3517,
        "addressLocality": "Brussels",
        "addressCountry": "Belgium",
        "streetAddress": "Rue de la Loi 1",
        "description": "Spacious apartment in the city center...",
        "image": "https://immovlan.be/images/property123.jpg",
        "floorSizeUnitCode": "M2",
        "floorSizeValue": 120,
        "numberOfRooms": 4,
        "numberOfBathroomsTotal": 2,
        "price": 350000,
        "priceCurrency": "EUR",
        "energyConsumption": "A",
        "isSold": false,
        "contactName": "John Doe",
        "contactPhone": "+32 123 456 789"
      }
    ]

---
## Directory Structure Tree

    Immovlan.be Scraper/
    ├── src/
    │   ├── main.py
    │   ├── routes/
    │   │   └── listings.py
    │   ├── extractors/
    │   │   ├── property_parser.py
    │   │   └── contact_parser.py
    │   ├── utils/
    │   │   ├── filters.py
    │   │   └── validators.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Real estate analysts** use it to track listing prices, so they can identify market trends.
- **Investors** use it to monitor opportunities, so they can make informed purchase decisions.
- **Agencies** use it to benchmark properties, so they can price listings competitively.
- **Researchers** use it to study housing supply, so they can analyze regional market dynamics.

---
## FAQs
**Can I filter properties by city and price range?**
Yes, the scraper supports filtering by location, minimum and maximum price, and multiple other criteria.

**Does it support both houses and apartments?**
Yes, it supports a wide range of property types and subtypes.

**Is geolocation data included?**
When available, latitude and longitude are extracted for mapping and spatial analysis.

**Can it handle large data volumes?**
It is designed to scale efficiently with controlled limits and structured outputs.

---
### Performance Benchmarks and Results

**Primary Metric:** Average extraction rate of several hundred listings per minute under standard conditions.

**Reliability Metric:** Consistently achieves a high success rate across diverse property categories.

**Efficiency Metric:** Optimized request handling minimizes resource usage while maintaining throughput.

**Quality Metric:** High data completeness with consistent field coverage across listings.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>

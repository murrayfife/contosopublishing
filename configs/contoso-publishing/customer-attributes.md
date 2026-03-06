# Contoso Publishing customer attributes

[← Back to Contoso Publishing](index.md)

## Customer Category Hierarchy

Contoso Publishing customers are organized into a three-tier hierarchy. The top-level categories group customer groups by channel and relationship type. Customer groups form the leaf level.

```
Contoso Publishing Customers
├── Institutional
│   ├── ACADEM — Academic & Research Institutions
│   │   ├── 300001 Woodgrove University
│   │   ├── 300002 Northridge Culinary Academy
│   │   ├── 300003 Lamna Research Institute
│   │   ├── 300004 Pacific Northwest Coffee School
│   │   └── 300005 Trey Research University
│   └── LIBRAR — Libraries
│       ├── 300017 Seattle Public Library System
│       ├── 300018 Thousand Oaks City Library
│       ├── 300019 Bellows College Library
│       └── 300020 New York Consolidated Library District
│
├── Trade / Reseller
│   ├── BOOKST — Bookstores & Retailers
│   │   ├── 300009 Litware Books
│   │   ├── 300010 Proseware Bookshop
│   │   ├── 300011 Consolidated Messenger Books
│   │   ├── 300012 Blue Yonder Booksellers
│   │   └── 300013 Winecoff & Birch Books
│   ├── DIGPLT — Digital Platforms
│   │   ├── 300014 Relecloud Digital
│   │   ├── 300015 Fabrikam eBooks
│   │   └── 300016 Datum Digital Media
│   └── PUBHSE — Publishing Houses
│       ├── 300026 VanArsdel Publishing
│       ├── 300027 Southridge Media Group
│       └── 300028 Alpine Press International
│
├── Direct / Individual
│   ├── AUTHOR — Authors & Contributors
│   │   ├── 300006 Marcus Hoffman
│   │   ├── 300007 Jennifer Walsh
│   │   └── 300008 David Chen
│   └── PRTSUB — Print Subscribers
│       ├── 300021 Sarah Mitchell
│       ├── 300022 James Rodriguez
│       ├── 300023 Emily Nakamura
│       ├── 300024 Thomas O'Brien
│       └── 300025 Priya Sharma
│
└── Internal
    └── INTERCO — Intercompany
        └── 300029 Contoso Coffee
```

| Top Category | Customer Groups | Rationale |
| ------------ | --------------- | --------- |
| Institutional | ACADEM, LIBRAR | Tax-exempt or grant-funded buyers; bulk orders; NET30 terms |
| Trade / Reseller | BOOKST, DIGPLT, PUBHSE | B2B channels that redistribute titles; volume discounts and royalty splits apply |
| Direct / Individual | AUTHOR, PRTSUB | End consumers or creator-buyers; smaller orders; COD or author-copy terms |
| Internal | INTERCO | Intercompany eliminations |

## Organizational Demographics

| Account | Name | Organization Size | Founded Year | Annual Revenue Range | Ownership Type |
| ------- | ---- | ----------------- | ------------ | -------------------- | -------------- |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | Large | 1891 | $500M - $1B | Non-profit |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | Small | 2005 | $10M - $50M | Private |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | Medium | 1967 | $100M - $500M | Non-profit |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | Small | 2012 | $1M - $10M | Private |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | Large | 1924 | $1B+ | Non-profit |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | Individual | | <$1M | Person |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | Individual | | <$1M | Person |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | Individual | | <$1M | Person |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | Small | 1998 | $1M - $10M | Private |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | Small | 2010 | $1M - $10M | Private |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | Medium | 1985 | $10M - $50M | Private |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | Small | 2003 | $1M - $10M | Private |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | Small | 2015 | $1M - $10M | Private |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | Medium | 2011 | $50M - $100M | Private |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | Medium | 2008 | $50M - $100M | Public |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | Large | 2006 | $100M - $500M | Public |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | Large | 1891 | $50M - $100M | Government |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | Small | 1964 | $1M - $10M | Government |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | Medium | 1932 | $10M - $50M | Non-profit |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | Large | 1911 | $100M - $500M | Government |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | Individual | | <$1M | Person |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | Individual | | <$1M | Person |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | Individual | | <$1M | Person |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | Individual | | <$1M | Person |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | Individual | | <$1M | Person |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | Medium | 1975 | $50M - $100M | Private |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | Large | 1962 | $500M - $1B | Public |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | Medium | 1989 | $10M - $50M | Private |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | Large | 1995 | $100M - $500M | Private |

## Industry Profile

| Account | Name | Industry Vertical | NAICS Code | Specialty |
| ------- | ---- | ----------------- | ---------- | --------- |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | Higher Education | 611310 | STEM and Liberal Arts |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | Vocational Education | 611519 | Culinary Arts and Hospitality |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | Research | 541712 | Environmental Science, Marine Biology |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | Vocational Education | 611519 | Coffee Science, Barista Training |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | Higher Education | 611310 | Computer Science, Data Analytics |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | Freelance Author | 711510 | Fiction, Literary Writing |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | Freelance Author | 711510 | Non-fiction, Business Writing |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | Freelance Author | 711510 | Technical Writing, Software |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | Retail - Books | 451211 | Independent General Interest |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | Retail - Books | 451211 | Academic and Technical |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | Retail - Books | 451211 | Chain Bookstore |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | Retail - Books | 451211 | Travel and Adventure |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | Retail - Books | 451211 | Literature and Poetry |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | Digital Media | 519130 | E-book Distribution Platform |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | Digital Media | 519130 | Consumer E-book Marketplace |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | Digital Media | 519130 | Audiobook and Podcast Platform |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | Public Library | 519120 | Urban Public Library System |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | Public Library | 519120 | Community Library |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | Academic Library | 519120 | College Academic Library |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | Public Library | 519120 | Metropolitan Library Consortium |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | Consumer | | |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | Consumer | | |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | Consumer | | |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | Consumer | | |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | Consumer | | |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | Publishing | 511130 | Trade Fiction and Non-fiction |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | Media and Publishing | 511130 | Multi-format Media Conglomerate |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | Publishing | 511130 | Outdoor, Nature, and Travel |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | Food and Beverage | 311920 | Coffee Roasting and Retail |

## Geographic Profile

| Account | Name | Region | Market Type | Urban Classification |
| ------- | ---- | ------ | ----------- | -------------------- |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | Pacific Northwest | Domestic | Urban |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | West Coast | Domestic | Suburban |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | Northeast | Domestic | Suburban |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | Pacific Northwest | Domestic | Urban |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | Mid-Atlantic | Domestic | Urban |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | Northeast | Domestic | Urban |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | Southeast | Domestic | Suburban |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | West Coast | Domestic | Urban |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | Pacific Northwest | Domestic | Urban |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | Midwest | Domestic | Urban |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | Southeast | Domestic | Urban |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | Mountain West | Domestic | Suburban |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | Northeast | Domestic | Urban |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | West Coast | International | Urban |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | Mid-Atlantic | Domestic | Urban |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | West Coast | International | Urban |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | Pacific Northwest | Domestic | Urban |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | West Coast | Domestic | Suburban |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | Midwest | Domestic | Suburban |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | Northeast | Domestic | Urban |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | Pacific Northwest | Domestic | Urban |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | Southwest | Domestic | Urban |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | West Coast | Domestic | Suburban |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | Midwest | Domestic | Rural |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | Southeast | Domestic | Urban |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | Northeast | International | Urban |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | Mid-Atlantic | International | Urban |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | Mountain West | International | Suburban |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | Pacific Northwest | International | Urban |

## Engagement Profile

| Account | Name | Customer Since | Acquisition Channel | Account Status | Engagement Tier |
| ------- | ---- | -------------- | ------------------- | -------------- | --------------- |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | 2019 | Trade Show | Active | Gold |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | 2021 | Referral | Active | Silver |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | 2020 | Sales Outreach | Active | Gold |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | 2022 | Web | Active | Bronze |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | 2018 | Trade Show | Active | Platinum |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | 2020 | Referral | Active | Silver |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | 2021 | Web | Active | Bronze |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | 2019 | Referral | Active | Gold |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | 2019 | Sales Outreach | Active | Silver |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | 2020 | Trade Show | Active | Silver |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | 2018 | Sales Outreach | Active | Gold |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | 2021 | Web | Active | Bronze |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | 2022 | Trade Show | Active | Bronze |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | 2019 | Sales Outreach | Active | Platinum |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | 2020 | Trade Show | Active | Gold |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | 2019 | Sales Outreach | Active | Platinum |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | 2018 | Sales Outreach | Active | Gold |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | 2021 | Web | Active | Bronze |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | 2020 | Trade Show | Active | Silver |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | 2018 | Sales Outreach | Active | Platinum |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | 2023 | Web | Active | Bronze |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | 2023 | Web | Active | Bronze |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | 2024 | Referral | Active | Bronze |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | 2023 | Web | Active | Silver |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | 2024 | Web | Active | Bronze |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | 2019 | Sales Outreach | Active | Gold |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | 2018 | Sales Outreach | Active | Platinum |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | 2020 | Trade Show | Active | Silver |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | 2018 | Intercompany | Active | Gold |

## Purchasing Behavior

| Account | Name | Preferred Format | Seasonality | Order Frequency | Avg Order Value | Preferred Subjects |
| ------- | ---- | ---------------- | ----------- | --------------- | --------------- | ------------------ |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | Hybrid | Academic Calendar | Quarterly | $5,000 - $10,000 | Science, Mathematics, Engineering |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | Print-only | Academic Calendar | Semi-annual | $1,000 - $5,000 | Culinary Arts, Food Science |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | Digital-only | Year-round | Monthly | $2,000 - $5,000 | Environmental Science, Research Methods |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | Print-only | Year-round | Annual | $500 - $1,000 | Coffee, Agriculture, Food Science |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | Hybrid | Academic Calendar | Monthly | $10,000 - $25,000 | Computer Science, Data Science, Mathematics |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | Print-only | Year-round | Semi-annual | $100 - $500 | Literary Fiction, Creative Writing |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | Hybrid | Year-round | Annual | $100 - $500 | Business, Leadership, Self-help |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | Digital-only | Year-round | Quarterly | $200 - $500 | Software Engineering, Cloud Computing |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | Print-only | Year-round | Monthly | $1,000 - $5,000 | General Fiction, Non-fiction |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | Print-only | Academic Calendar | Monthly | $2,000 - $5,000 | Textbooks, Reference |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | Print-only | Year-round | Weekly | $5,000 - $10,000 | General Fiction, Children's, Non-fiction |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | Print-only | Year-round | Monthly | $1,000 - $5,000 | Travel, Outdoor Recreation, Maps |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | Print-only | Year-round | Monthly | $500 - $1,000 | Literary Fiction, Poetry, Essays |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | Digital-only | Year-round | Weekly | $10,000 - $25,000 | All Genres |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | Digital-only | Year-round | Weekly | $5,000 - $10,000 | Fiction, Non-fiction, Self-help |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | Digital-only | Year-round | Weekly | $25,000+ | All Genres, Audiobooks |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | Hybrid | Year-round | Monthly | $5,000 - $10,000 | General Collection, Children's, Reference |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | Print-only | Year-round | Quarterly | $1,000 - $5,000 | General Fiction, Non-fiction, Children's |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | Hybrid | Academic Calendar | Quarterly | $2,000 - $5,000 | Textbooks, Journals, Reference |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | Hybrid | Year-round | Weekly | $10,000 - $25,000 | All Genres, Multilingual |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | Print-only | Year-round | Monthly | <$100 | Fiction, Mystery |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | Print-only | Year-round | Monthly | <$100 | Science Fiction, Technology |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | Print-only | Year-round | Monthly | <$100 | Literary Fiction, Poetry |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | Print-only | Year-round | Monthly | <$100 | History, Biography |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | Hybrid | Year-round | Monthly | <$100 | Non-fiction, Wellness, Cooking |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | Hybrid | Year-round | Weekly | $10,000 - $25,000 | All Genres |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | Hybrid | Year-round | Weekly | $25,000+ | All Genres, Digital Media |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | Print-only | Year-round | Monthly | $5,000 - $10,000 | Travel, Nature, Photography |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | Print-only | Year-round | Quarterly | $2,000 - $5,000 | Coffee, Food Science, Training Manuals |

## Contract and Digital Readiness

| Account | Name | Contract Type | LMS Platform | Digital Adoption Level |
| ------- | ---- | ------------- | ------------ | ---------------------- |
| [300001](../../data/customers/records/ACADEM/300001.md) | Woodgrove University | Volume Agreement | Canvas | Mainstream |
| [300002](../../data/customers/records/ACADEM/300002.md) | Northridge Culinary Academy | Standard | Moodle | Laggard |
| [300003](../../data/customers/records/ACADEM/300003.md) | Lamna Research Institute | Volume Agreement | Blackboard | Early Adopter |
| [300004](../../data/customers/records/ACADEM/300004.md) | Pacific Northwest Coffee School | Standard | | Laggard |
| [300005](../../data/customers/records/ACADEM/300005.md) | Trey Research University | Volume Agreement | Canvas | Early Adopter |
| [300006](../../data/customers/records/AUTHOR/300006.md) | Marcus Hoffman | Standard | | Mainstream |
| [300007](../../data/customers/records/AUTHOR/300007.md) | Jennifer Walsh | Standard | | Mainstream |
| [300008](../../data/customers/records/AUTHOR/300008.md) | David Chen | Standard | | Early Adopter |
| [300009](../../data/customers/records/BOOKST/300009.md) | Litware Books | Standard | | Laggard |
| [300010](../../data/customers/records/BOOKST/300010.md) | Proseware Bookshop | Standard | | Laggard |
| [300011](../../data/customers/records/BOOKST/300011.md) | Consolidated Messenger Books | Volume Agreement | | Mainstream |
| [300012](../../data/customers/records/BOOKST/300012.md) | Blue Yonder Booksellers | Standard | | Laggard |
| [300013](../../data/customers/records/BOOKST/300013.md) | Winecoff & Birch Books | Standard | | Laggard |
| [300014](../../data/customers/records/DIGPLT/300014.md) | Relecloud Digital | Volume Agreement | | Early Adopter |
| [300015](../../data/customers/records/DIGPLT/300015.md) | Fabrikam eBooks | Volume Agreement | | Early Adopter |
| [300016](../../data/customers/records/DIGPLT/300016.md) | Datum Digital Media | Volume Agreement | | Early Adopter |
| [300017](../../data/customers/records/LIBRAR/300017.md) | Seattle Public Library System | Volume Agreement | | Mainstream |
| [300018](../../data/customers/records/LIBRAR/300018.md) | Thousand Oaks City Library | Standard | | Laggard |
| [300019](../../data/customers/records/LIBRAR/300019.md) | Bellows College Library | Standard | Blackboard | Mainstream |
| [300020](../../data/customers/records/LIBRAR/300020.md) | New York Consolidated Library District | Volume Agreement | | Early Adopter |
| [300021](../../data/customers/records/PRTSUB/300021.md) | Sarah Mitchell | Subscription | | Mainstream |
| [300022](../../data/customers/records/PRTSUB/300022.md) | James Rodriguez | Subscription | | Early Adopter |
| [300023](../../data/customers/records/PRTSUB/300023.md) | Emily Nakamura | Subscription | | Laggard |
| [300024](../../data/customers/records/PRTSUB/300024.md) | Thomas O'Brien | Subscription | | Laggard |
| [300025](../../data/customers/records/PRTSUB/300025.md) | Priya Sharma | Subscription | | Mainstream |
| [300026](../../data/customers/records/PUBHSE/300026.md) | VanArsdel Publishing | Volume Agreement | | Mainstream |
| [300027](../../data/customers/records/PUBHSE/300027.md) | Southridge Media Group | Volume Agreement | | Early Adopter |
| [300028](../../data/customers/records/PUBHSE/300028.md) | Alpine Press International | Standard | | Mainstream |
| [300029](../../data/customers/records/INTERCO/300029.md) | Contoso Coffee | Intercompany | | Mainstream |

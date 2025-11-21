National Land Commission Website Replica

Overview

This project is a static replica of the National Land Commission Secretariat (NLCS) of Bhutan website, developed as part of the Front End Web Development I, CA3 assignment. It is built using HTML5 and CSS3, mirroring the design and functionality of the official NLCS website. The site features a multi-page structure with responsive layouts, interactive navigation, and content sections for services, about us, vacancies, and more, showcasing front-end development skills in semantic markup, CSS styling, and responsive design.

Project Structure

📂 nlcs-website-replica/
├── 📄 index.html                       # Homepage with slider, services, news, and feedback
├── 📄 services.html                    # Services page with categorized service icons
├── 📄 about-us.html                    # About Us page with history, vision, mission, and values
├── 📄 vacancy.html                     # Vacancy announcements page with job postings
├── 📂 css/                            # CSS stylesheets for styling and layout
│   ├── 📄 master.css                  # Global styles, reset, and navigation
│   ├── 📄 index.css                   # Homepage-specific styles for slider and sections
│   ├── 📄 services.css                # Styles for services page grid and categories
│   ├── 📄 about-us.css                # About Us page-specific styles
│   ├── 📄 background.css              # Styles for background and vision/mission sections
│   └── 📄 vacancy.css                 # Styles for vacancy page grid and bulletin items
├── 📂 attached_assets/                # Image assets for the website
│   ├── 🖼️ NLCS_head.png              # Header logo for all pages
│   ├── 🖼️ NLCS_Logo.png              # Organization logo used in news and vacancy sections
│   ├── 🖼️ background1_1760447619776.jpg  # About Us page background image
│   ├── 🖼️ nsdi1_1760447619778.jpeg   # Homepage slider image
│   ├── 🖼️ video_thumb1_1760445823797.jpg  # Video thumbnail for cadastral resurvey
│   ├── 🖼️ video_thumb2_1760445823797.jpg  # Video thumbnail for Bhutan NSDI
│   ├── 🖼️ person1_1760445823797.jpg  # Avatar image for vacancy items
│   ├── 🖼️ Transaction.png            # Service icon for Transaction
│   ├── 🖼️ Land Use Certificate (LUC).png  # Service icon for LUC
│   ├── 🖼️ Land Acquistion & Satshab.png   # Service icon for Acquisition & Satshab
│   ├── 🖼️ Land Exchange.png          # Service icon for Land Exchange
│   ├── 🖼️ Land Lease Services.png    # Service icon for Land Lease Services
│   ├── 🖼️ Geodetic Survey.png        # Service icon for Geodetic Survey
│   ├── 🖼️ CORS Facility.png          # Service icon for CORS Facility
│   ├── 🖼️ Topographic Service.png    # Service icon for Topographic Service
│   ├── 🖼️ Calibration.png            # Service icon for Calibration
│   ├── 🖼️ Hiring Services.png        # Service icon for Hiring Services
│   ├── 🖼️ Cadastral Survey Lisensing.png  # Service icon for Cadastral Survey Licensing
│   ├── 🖼️ Land Dispute Settlement.png     # Service icon for Land Dispute Settlement
│   ├── 🖼️ circle arrow.png           # Arrow icon for More button
│   └── 🖼️ Share-PNG_arrow.png        # Share icon for video section


Technology Stack

HTML5: Semantic markup for structured content across all pages.
CSS3: Styling with CSS Grid, Flexbox, and media queries for responsive design.

Design System
Color Palette

The website uses a consistent color scheme defined in master.css:

--brown: #75430c - Primary brand color for text, headings, and accents.
--dark-red: #800000 - Button backgrounds and hover effects.
--dark-blue: #001f3f - Link colors in navigation and content.
--yellow: #ffd700 - Active state highlighting for navigation and hover effects.
--green: #228b22 - Links in news and video sections.
--dark-green: #005b30 - News badges for emphasis.
--white: #ffffff - Backgrounds and text for contrast.
--black: #000000 - Text and button colors.
--border: #e0e0e0 - Borders and dividers for sections and grids.
--bg-light: #f8f9fa - Light background for footer and featured items.

Typography

Font Family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Ubuntu, sans-serif for a modern, system-native look.
Base Font Size: 16px with responsive adjustments to 14px on mobile (≤480px).
Line Height: 1.6 for readability across paragraphs and text blocks.
Headings: h1 (About Us), h3 (section titles), and h4 (news/vacancy titles) with sizes ranging from 2em to 1.3em.

Features
Homepage (index.html)

Image Slider: A Swiper-based slider with one active slide (and one commented-out slide) featuring an image, title, description, and external link. Includes pagination and navigation buttons.
Services Section: Displays five service items (Transaction, Land Use Certificate, Land Acquisition & Satshab, Land Exchange, Land Lease Services) with icons and a "More" button linking to services.html.
News & Events: A three-column grid with news articles, each containing an image, badge, title, metadata, and a "Read More" link.
Video Section: Two video cards with thumbnails, play button overlays, titles, and external links to Facebook videos.
Feedback Form: A form with name, email (required), message, and file upload fields, styled with .form-element.
Location Map: An embedded Google Maps iframe showing the NLCS location in Thimphu, Bhutan.
Customer Service: Contact details including phone, email, address, and postbox.

Services Page (services.html)

Category Headers: Three categories (Properties, Geospatial, Regulatory) displayed in a flex layout.
Services Grid: A three-column grid with 11 service items (Transaction, Geodetic Survey, Cadastral Survey Licensing, Land Use Certificate, CORS Facility, Land Dispute Settlement, Land Acquisition & Satshab, Topographic Service, Land Exchange, Calibration, Land Lease Services, Hiring Services) with icons and descriptions.
Responsive Design: Grid collapses to a single column on screens ≤768px.

About Us Page (about-us.html)

Background Section: Historical overview of NLCS with an image and caption, detailing land administration history and legislation (Land Act 2007).
Vision, Mission, Values (VMV): A flex container with three sections:
Vision: Describes a "Spatially Enabled Nation" goal by 2034.
Mission: Lists five objectives for land administration and geospatial data.
Core Values: Introduces the "LEAP" framework (Leadership, Entrepreneurship, Accountability, Professionalism) with detailed explanations.

Responsive Design: VMV container stacks vertically on screens ≤768px.

Vacancy Page (vacancy.html)

Vacancy Grid: A three-column grid with three job postings, each featuring an image, news badge, avatar, title, description, "Read More" link, and metadata (date, comments).
Avatar Styling: Circular avatars with a negative margin to overlap images, styled with borders and background.
Responsive Design: Grid collapses to a single column on screens ≤768px.

Responsive Design
The website adopts a mobile-first approach with the following breakpoints defined in master.css:

Desktop (>768px): Multi-column layouts for grids (e.g., three columns for services and vacancies), horizontal navigation, and full-width sliders.
Tablet (≤768px): Single-column grids, stacked flex containers (e.g., .feedback-location, .vmv-container), hamburger menu for navigation, and reduced slider height (300px).
Mobile (≤480px): Smaller font size (14px), reduced padding for header and navigation, and centered content for improved usability.

Mobile Navigation

Hamburger Menu: A toggle (☰) appears on screens ≤768px, revealing a stacked navigation menu with the .show class.
Dropdown Menus: Submenus (e.g., Downloads, About Us, Information Bulletin) collapse into a vertical layout on mobile.
Active State: Highlighted with --yellow: #ffd700 for the current page across all screen sizes.

Navigation System

Sticky Header: Fixed header with logo (NLCS_head.png) and eSaKor Portal button (https://esakor.nlcs.gov.bt/).
Multi-level Navigation: Dropdown menus for Downloads, About Us, and Information Bulletin, styled with .dropdown-toggle and .dropdown classes.
Active State: Current page links are styled with .active class, using --yellow: #ffd700 for text and bold font.
Mobile Toggle: JavaScript (not provided) is assumed to toggle the .show class on .nav-container ul for mobile menu visibility.

Running the Project

Clone the Repository:git clone <repository-url>
cd nlcs-website-replica

Serve the Project:
Use a local server (e.g., Live Server in VS Code, or Python's HTTP server):python -m http.server 8000

Alternatively, open index.html directly in a browser (note: some features like external links may require a server).

Dependencies:
Ensure the attached_assets/ folder contains all listed images.

Access the Site:
Open http://localhost:8000 in a browser to view the homepage.
Navigate to other pages (services.html, about-us.html, vacancy.html) via the navigation menu.

Browser Compatibility

Supported Browsers: Modern browsers (Chrome, Firefox, Safari, Edge) with support for CSS Grid, Flexbox, and CSS custom properties.
Limitations: No polyfills included for legacy browsers (e.g., IE11), which may not support CSS variables or modern layout features.
Tested: Verified on Chrome and Firefox as of October 18, 2025.

Recent Updates (October 18, 2025)

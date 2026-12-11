
# Hotel Vacanța — Hotel & Tourism Platform

A production-ready hotel website developed from scratch for a real client in Romania, combining a public-facing hospitality platform with dynamic vacation package filtering and administrative content management.

The application is built with Ruby on Rails and PostgreSQL, with a focus on maintainable architecture, relational data modelling, responsive design and business-specific functionality.

## Live Website

https://www.hotelvacanta.ro

## Screenshots

<img width="1906" height="871" alt="Hotel Vacanța website homepage" src="https://github.com/user-attachments/assets/67ee5273-f1ca-4817-a7fb-01c448bc3dd8" />

## Tech Stack

### Backend

- Ruby on Rails 7.1
- PostgreSQL
- Active Record
- Action Mailer
- ERB

### Frontend

- JavaScript
- Stimulus
- Bootstrap
- CSS
- Flatpickr

### Infrastructure & Integrations

- Heroku
- Git & GitHub
- Google Analytics 4
- Google Search Console
- Custom domain and SSL configuration

## Core Features

### Dynamic Vacation Package Filtering

- Management of over 70 vacation package offers
- Dynamic filtering based on visitor selections
- Grouped presentation of vacation packages
- Structured relationships between offer programs and variants
- Contextual information passed into customer enquiries
- Dynamic date restrictions using Flatpickr

### Contact & Email System

- Customer enquiry forms
- Action Mailer integration
- Structured email notifications
- Selected vacation package information included in customer enquiries
- Production email delivery

### Content Management

- Administrative blog dashboard
- Blog publication management
- Newsletter subscriptions
- Custom image galleries
- Fullscreen image viewer

### SEO & Analytics

- Search engine optimization
- Google Analytics 4 integration
- Google Search Console configuration
- Cookie consent management
- HTTPS and domain redirection

### User Experience

- Responsive layouts across desktop, tablet and mobile
- Interactive offer filtering without full page reloads
- Dynamic calendar restrictions
- Custom media presentation

## Application Architecture

The application follows the Ruby on Rails MVC architecture, separating database models, business logic, presentation and client-side interactions.

```text
app/
├── models/
├── controllers/
├── views/
├── helpers/
├── mailers/
└── javascript/
    └── controllers/

config/
db/
├── migrate/
└── seeds.rb
```

### Database Modelling

The vacation package system uses relational database modelling to separate offer programs from their individual variants.

Key models include:

- `OfferProgram`
- `OfferVariant`

This structure reduces data duplication and supports the management and presentation of multiple package configurations.

Database migrations, indexes and seed data support structured data management and application maintainability.

### Frontend Interaction

Stimulus controllers manage client-side interactions while Rails handles server-side rendering and business logic.

HTML data attributes connect server-rendered offer information with JavaScript filtering functionality.

This approach provides dynamic user interactions without introducing the complexity of a separate frontend application.

### Presentation Logic

Rails helpers encapsulate reusable presentation logic, including offer labels and contextual package information.

This keeps view templates more readable and separates formatting responsibilities from application logic.

## Technical Challenges & Solutions

### Managing Complex Vacation Packages

The hotel provides numerous vacation packages with different configurations and conditions.

A relational model structure separates offer programs and variants, allowing package information to be organized and presented consistently.

### Dynamic Offer Filtering

Visitors need to navigate a large number of offers without manually searching through every package.

Stimulus controllers use structured HTML data attributes to dynamically display matching offers based on user selections.

### Preserving Customer Enquiry Context

The hotel reception needs to understand which vacation package a visitor is interested in.

Selected offer information is carried into the enquiry workflow and included in email notifications, reducing ambiguity in customer communication.

### Contact Form & Dynamic Date Selection

The contact page integrates Flatpickr to manage arrival and departure date selection with dynamic calendar restrictions.

The datepicker applies business-specific rules to guide visitors toward valid stay dates.

The enquiry form also preserves selected vacation package information and includes it in the email notification sent to the hotel reception.

### Production Deployment

The application is deployed on Heroku with PostgreSQL, production email configuration, a custom domain and HTTPS.

## Local Development

### Prerequisites

- Ruby
- Bundler
- PostgreSQL
- Git

### Installation

Install dependencies:

```bash
bundle install
```

Prepare the database:

```bash
bin/rails db:prepare
```

Start the Rails server:

```bash
bin/rails server
```

The application runs locally at `http://localhost:3000`.

Environment-specific credentials must be configured locally and must not be committed to version control.

## Project Status

Deployed in production for a real client.

The application is maintained and updated according to evolving business requirements.

## Developer

**Emilia Grama — Full-Stack Web Developer**

- Portfolio: https://emiliagrama.com

## Project Type

Commercial client project, independently designed, developed and deployed.

Hotel branding, photographs and commercial content belong to their respective rights holders.


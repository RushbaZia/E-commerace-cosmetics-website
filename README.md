# E-Commerce Cosmetics Website — Pretty

# What it does
# Client side
Browse products by category, with product pages and images
Shopping cart, checkout and payment with Stripe
Order tracking and a user dashboard — orders by status: Completed, In Process, Pending, Declined
Product reviews and comments
Blog posts with Load More, and an About page

# Admin & Manager side
Three dashboards: Admin, Manager and User — each with its own sidebar and views
Admin dashboard with stats (categories, products, posts, managers, users) and an earnings chart
Product and category management
Roles and permissions (Spatie) — Admin, Manager and User roles
Shipping management and price packages
Blog posts, tags and comments management — comments are also visible on the admin panel

# Tech Stack
Laravel 10 — PHP 8.1, MVC, Eloquent ORM, Blade templates
MySQL — database
Spatie Laravel Permission — roles and permissions
Stripe — payments
Laravel Sanctum — API authentication
Vite, SCSS, CSS, JavaScript — frontend build and styling

# Project Structure
app/ — models, controllers and application logic
routes/ — web and API routes
resources/views/ — Blade templates (separate admin and client themes)
database/ — migrations, factories and seeders
public/ — public files and images

# How to Run
Clone the repository:
git clone https://github.com/RushbaZia/E-commerace-cosmetics-website.git
Install PHP dependencies:
composer install
Copy the environment file and set your database and Stripe keys in it:
cp .env.example .env
php artisan key: generate
Run the migrations:
php artisan migrate
Install frontend dependencies and build the assets:
npm install
npm run dev
Start the server:
php artisan serve

# What I Learned
Building a full-stack Laravel app — MVC, routing, Blade and Eloquent
Many-to-many relationships (products and categories)
Roles and permissions with Spatie, and separate admin and client dashboards
Stripe payments, checkout flow and order tracking
Admin and client themes in one project

# Author
Rushba Zia

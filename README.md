# E-Commerce Cosmetics Website — Pretty

# What it does
# Client side
Browse products by category, with product pages and images
Shopping cart, checkout and payment with Stripe
Order tracking and a user dashboard — orders by status: Completed, In Process, Pending, Declined
Product reviews and comments
Blog posts with Load More, and an About page
<img width="1920" height="5134" alt="3-AboutPage" src="https://github.com/user-attachments/assets/83bf1898-4bae-43e4-b243-506f938d46a9" />
<img width="1920" height="7933" alt="2-HomePage" src="https://github.com/user-attachments/assets/70a5b6df-e5dd-41ee-9331-3f88507e3523" />
<img width="1920" height="940" alt="1-LoginPage" src="https://github.com/user-attachments/assets/9ffa3773-d6d1-4bb5-96db-30bed7da3993" />
<img width="1920" height="3895" alt="7-Contact" src="https://github.com/user-attachments/assets/7f3f54bb-a1b8-49ce-8a80-c704b11ef4da" />
<img width="1920" height="3471" alt="6-CheckoutPage" src="https://github.com/user-attachments/assets/2ee08f16-dee1-41e5-b984-2658ac38f795" />
<img width="1942" height="5086" alt="5-ShopPage" src="https://github.com/user-attachments/assets/9c4759ee-09a7-4a0d-99fc-cc17f39e81d6" />
<img width="1920" height="4258" alt="4-BlogPage" src="https://github.com/user-attachments/assets/8130dac2-19cd-4fe5-9a64-b8aab3abee92" />

# Admin & Manager side
Three dashboards: Admin, Manager and User — each with its own sidebar and views
Admin dashboard with stats (categories, products, posts, managers, users) and an earnings chart
Product and category management
Roles and permissions (Spatie) — Admin, Manager and User roles
Shipping management and price packages
Blog posts, tags and comments management — comments are also visible on the admin panel

<img width="1920" height="949" alt="User-Dashboard" src="https://github.com/user-attachments/assets/c382c6ec-3e5a-46f3-a05c-eb265a392eb2" />
<img width="1920" height="1270" alt="Manager-Dashboard" src="https://github.com/user-attachments/assets/ca4c63cc-c8ae-41c0-bcff-e5739f6ee663" />
<img width="1920" height="1270" alt="Admin-Dashboard" src="https://github.com/user-attachments/assets/ddc72b0c-9efc-4af2-bf68-df9f47cdfff3" />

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


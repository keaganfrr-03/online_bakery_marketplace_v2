<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0c2231,100:10405a&text=Online%20Bakery%20Marketplace&fontColor=f2fbff&fontSize=42&fontAlignY=36&desc=Crumb%20%26%20Co.%20%C2%B7%20version%202%20%C2%B7%20bakeries%20sell,%20customers%20buy&descSize=17&descAlignY=57" width="100%" alt="Online Bakery Marketplace, Crumb and Co., version 2">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2-63cdf5?style=for-the-badge&labelColor=0c2231" alt="Version 2">
  <img src="https://img.shields.io/badge/Django-5.1-63cdf5?style=for-the-badge&logo=django&logoColor=white&labelColor=0c2231" alt="Django 5.1">
  <img src="https://img.shields.io/badge/Python-3.11-63cdf5?style=for-the-badge&logo=python&logoColor=white&labelColor=0c2231" alt="Python 3.11">
  <img src="https://img.shields.io/badge/MySQL-database-63cdf5?style=for-the-badge&logo=mysql&logoColor=white&labelColor=0c2231" alt="MySQL">
  <img src="https://img.shields.io/badge/Stripe-test%20mode-63cdf5?style=for-the-badge&logo=stripe&logoColor=white&labelColor=0c2231" alt="Stripe test mode">
  <img src="https://img.shields.io/badge/REST-API-63cdf5?style=for-the-badge&logo=django&logoColor=white&labelColor=0c2231" alt="REST API">
</p>

<p align="center">
  <a href="#can"><img src="https://img.shields.io/badge/What%20it%20does-10405a?style=for-the-badge" alt="What it does"></a>
  <a href="#fit"><img src="https://img.shields.io/badge/How%20it%20fits-10405a?style=for-the-badge" alt="How it fits"></a>
  <a href="#start"><img src="https://img.shields.io/badge/Start-10405a?style=for-the-badge" alt="Start"></a>
  <a href="#demo"><img src="https://img.shields.io/badge/Demo%20accounts-10405a?style=for-the-badge" alt="Demo accounts"></a>
  <a href="#versions"><img src="https://img.shields.io/badge/Versions-10405a?style=for-the-badge" alt="Versions"></a>
  <a href="#where"><img src="https://img.shields.io/badge/Where%20is%20what-10405a?style=for-the-badge" alt="Where is what"></a>
</p>

<img src="web_app/static/images/logo.png" width="130" align="right" alt="Crumb and Co. logo">

**Crumb & Co.** is an online marketplace for baked goods. Bakeries (vendors) put their products online, customers shop and pay, and admins look after the whole site. It is built with Django and a MySQL database, and card payments go through Stripe in test mode.

The demo comes with sample bakeries, 11 categories (cakes, breads, pastries, cookies, donuts, muffins, pizza, buns, pies, cupcakes and brownies) and products with pictures.

<p align="center">
  <img src="media/products/cakes/cake1.jpg" width="24%" alt="Chocolate cake">
  <img src="media/products/cupcakes/cupcake1.jpg" width="24%" alt="Cupcake">
  <img src="media/products/donuts/donut3.jpg" width="24%" alt="Donut">
  <img src="media/products/cookies/cookie1.jpg" width="24%" alt="Cookies">
</p>

<a id="can"></a>

## 🍰 What it does

Many bakeries sell on one site. There are three kinds of users:

<details open>
<summary><b>🛒 Customers</b></summary>

- Browse baked goods by category, search, and open a product page.
- Put products in the cart, change amounts, and check out.
- Pay by card through **Stripe** (test mode) or pick cash on delivery.
- See past orders and invoices, and print or download the order history.
- Change their own profile.

</details>

<details>
<summary><b>🧁 Vendors (the bakeries)</b></summary>

- Log in with a username, password **and their Vendor ID**.
- Add, change and delete products, with a picture, price and stock.
- See stock, orders, sales, customers and an activity log.
- Change an order's status (pending, paid, cancelled).
- Make reports to print or download as PDF.
- Settings: currency (R by default), low-stock warning, alerts for new orders.

</details>

<details>
<summary><b>🛠️ Admins</b></summary>

- One dashboard for the whole site.
- Manage vendors, customers, products, categories and orders.
- Analytics, and sales, vendor and customer reports to view or download.
- Site settings, backups and the admin account.
- The Django admin page is at `/admin`.

</details>

<details>
<summary><b>🔌 REST API</b></summary>

Built with Django REST framework, at `/api/`: users, profiles, categories, products, cart and orders.

</details>

<a id="fit"></a>

## 🧭 How it fits together

```mermaid
flowchart LR
    C["<b>Customers</b><br/>shop and pay"]
    V["<b>Vendors</b><br/>bakeries sell"]
    A["<b>Admins</b><br/>run the site"]
    D["<b>Django app</b><br/>pages + REST API"]
    M["<b>MySQL</b><br/>users, products, orders"]
    S["<b>Stripe</b><br/>card payments, test mode"]

    C --> D
    V --> D
    A --> D
    D <--> M
    D <-->|checkout and webhook| S

    classDef main fill:#10405a,stroke:#63cdf5,color:#f2fbff,stroke-width:2px
    classDef side fill:#0c2231,stroke:#3f93b8,color:#e2f2fa,stroke-width:1.5px
    class D main
    class C,V,A,M,S side
```

<a id="start"></a>

## 🚀 Start

You need **Python 3.11** and a **MySQL** server on your PC.

1. Get the code:
   ```powershell
   git clone https://github.com/keaganfrr-03/online_bakery_marketplace_v2.git
   cd online_bakery_marketplace_v2
   ```
2. Make a virtual environment and turn it on:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\activate
   ```
3. Install what the app needs:
   ```powershell
   pip install -r requirements.txt
   ```
4. Fill in the `.env` file in the main folder with your own details:
   ```ini
   DB_NAME=bakery_db
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_HOST=localhost
   DB_PORT=3306
   SECRET_KEY=your_django_secret_key
   DEBUG=True
   STRIPE_SECRET_KEY=sk_test_your_key
   STRIPE_PUBLISHABLE_KEY=pk_test_your_key
   STRIPE_WEBHOOK_SECRET=whsec_your_secret
   ```
5. In MySQL, make an empty database with the same name as `DB_NAME` (for example `bakery_db`).
6. Make the tables and add the demo data:
   ```powershell
   python manage.py migrate
   python manage.py seed_db
   ```
   `python manage.py seed_db --force` deletes all products, categories, orders and carts, then adds the demo data again. Users stay.
7. Start the site:
   ```powershell
   python manage.py runserver
   ```

| Open | Address |
|:--|:--|
| The shop | http://localhost:8000 |
| Django admin | http://localhost:8000/admin |
| REST API | http://localhost:8000/api/ |

<details>
<summary><b>💳 Stripe test payments</b></summary>

1. Make a free account at [dashboard.stripe.com](https://dashboard.stripe.com/) and stay in **test mode**.
2. Go to **Developers → API keys** and copy the publishable and secret test keys into `.env`.
3. Pay with one of Stripe's public test cards. Use any date in the future and any 3 numbers as CVC.

| Card | Number | What happens |
|:--|:--|:--|
| Visa | `4242 4242 4242 4242` | Payment works |
| Visa | `4000 0000 0000 9995` | Payment fails (not enough money) |
| Mastercard | `5555 5555 5555 4444` | Payment works |
| American Express | `3782 822463 10005` | Payment works |

No real money is used in test mode.

</details>

<a id="demo"></a>

## 👤 Demo accounts

`seed_db` makes these accounts on your own PC. They are only for testing.

| Role | Username | Password |
|:--|:--|:--|
| Admin (also Django admin) | `admin` | `admin` |
| Admin | `eddie` | `adminpass` |
| Vendor | `vendor1` | `vendorpass` |
| Customer | `customer1` | `customerpass` |

<details>
<summary><b>🔑 Vendor IDs</b></summary>

Vendors also need their **Vendor ID** to log in. A new vendor gets one by itself. To see or set them:

```powershell
python manage.py assign_vendor_ids --username vendor1   # show or give vendor1 an ID
python manage.py assign_vendor_ids                      # give an ID to every vendor without one
python manage.py assign_vendor_ids --all                # make new IDs for all vendors
```

</details>

<a id="versions"></a>

## 🗂️ Versions

| Version | What is in it |
|:--|:--|
| [v1](https://github.com/keaganfrr-03/online_bakery_marketplace_v1) | The first version of the marketplace |
| **v2** (this one) | A new glass look on the login and sign-up pages, a cell number on accounts, and pictures for categories |

<a id="where"></a>

## 📁 Where is what

| Folder | What is in it |
|:--|:--|
| [`bakery_app`](bakery_app) | Django settings and every page address |
| [`web_app`](web_app) | The app: models, views, forms and the REST API |
| [`web_app/templates`](web_app/templates) | The pages, with folders for [vendors](web_app/templates/vendor) and [admins](web_app/templates/admins) |
| [`web_app/static`](web_app/static) | The look (CSS), the logo and pictures |
| [`web_app/management/commands`](web_app/management/commands) | `seed_db`, `assign_vendor_ids` and `cleanup_users` |
| [`media/products`](media/products) | Product pictures, one folder per category |

<br>

<p align="center">
  Shared by Keagan · <a href="https://github.com/keaganfrr-03">more projects</a>
</p>

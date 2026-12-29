# CSE 335 — Course Summary

| Field | Value |
|-------|-------|
| Code | CSE 335 *(official Bologna archive PDF listed under legacy code CSE 236)* |
| Title | Web Programming |
| Department | Computer Engineering (Akdeniz University) |
| Year | 3 *(elective; previously 4th semester CSE 236)* |
| Credits / ECTS | 4 Credits / 6 ECTS (4 T+U, 176 hours total workload) |
| Language | English |
| Prerequisites | CSE 102L & CSE 102T |
| Instructor / Coordinator | Prof. Dr. Melih Günay |

## Course Objective & Scope

Hands-on learning of the most commonly used web development technologies for building full-stack web applications: **Client-Server Architecture**, **HTML5**, **CSS**, **JavaScript**, **PHP**, **Databases (MySQL / PDO / JDBC)**, and the **CodeIgniter MVC Framework**.

## Grading Breakdown (from Official Syllabus PDF)

| Assessment | Count | Weight |
|---|---:|---:|
| Midterm Exams (Ara Sınav / Yıl İçi) | 2 | 30% |
| Homework / Seminar | 1 | 10% |
| Term Project (Dönem Ödevi / Proje) | 1 | 20% |
| Final Exam (Yarıyıl Sonu Sınavı) | 1 | 40% |
| **Total** | | **100%** |

## Term Project Case Study (`assignments/car-fleet-project/requirements.txt`)

- **Autonomous Car Fleet Software:** Full-stack web application with dual portals:
  - **Administrator Side:** Login & password recovery, fleet listing with brand & star-rating filters, user directory, fleet statistics (electricity cost, revenue), live car status/route/renter view, map of cars & battery stations, battery levels, and real-time autonomous car video feed.
  - **User Side:** Login, password recovery & signup, car rental, payment info, profile/settings management, start-to-end destination & alternative route/cost/car selection, live route observation, and star-based experience reviews.

## Weekly Outline (Official Syllabus)

1. Web Teknolojileri (Client-Server architecture, XAMPP/Apache, project requirement analysis & UI design)
2. HTML5 (Document structure, semantic elements, relative vs. absolute file paths)
3. HTML5 (Forms, inputs, accessibility, validation)
4. CSS (Cascading order, specificity, box model, Flexbox & Grid)
5. JavaScript (Syntax, types, arrays, functions, events)
6. JavaScript (DOM manipulation — e.g. dynamic `<select>` population via `forEach`)
7. Arasınav (Midterm Exam)
8. PHP Genel Bakış (Server-side execution on Apache/XAMPP)
9. *(Ara sınav / uygulama haftası)*
10. PHP Temelleri (Variables, arrays, functions, form handling with `$_GET`/`$_POST`)
11. PHP — Veritabanları (Relational DB access, PDO/MySQLi & JDBC comparison, user authentication with `email`, `password`, automatic date, and `is_active` columns)
12. PHP Gelişmiş Konular (Sessions, cookies, file uploads, JSON APIs, web security)
13. PHP — CodeIgniter Framework (MVC architecture, routing, controllers, views)
14. PHP — CodeIgniter Framework (Models, query builder, form validation, project integration)

## Course Materials & References

- **Official Syllabus PDF:** [`resources/syllabus/cse-236-web-programming-syllabus.pdf`](resources/syllabus/cse-236-web-programming-syllabus.pdf)
- **Primary Online Reference (cited in syllabus):** W3Schools — HTML, CSS, JavaScript & PHP Tutorials (`https://www.w3schools.com/html/default.asp`)
- **In-Class Notes & Code:** `resources/notes/` and `resources/code/week4-cars-select.html`

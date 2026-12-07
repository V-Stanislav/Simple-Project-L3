# Secțiune Galerie Foto (HTML5 & CSS Grid)

Acest proiect conține structura HTML și stilizarea CSS necesare pentru a adăuga o secțiune de galerie foto responsivă într-o pagină web existentă.

## 📁 Structura Fișierelor

* **`index.html`**: Conține structura semantică a secțiunii (`<section id="galerie">`), titlul acesteia și un container de tip grilă cu 3 imagini placeholder.
* **`style.css`**: Conține regulile de stilizare bazate pe **CSS Grid** pentru afișarea imaginilor pe 3 coloane, spațierea acestora și adaptarea pentru dispozitive mobile.

## ✨ Caracteristici Principale

* **HTML5 Semantic**: Utilizează tag-uri moderne (`<section>`, `<h2>`) pentru o structură curată și accesibilă.
* **Layout CSS Grid**: Imaginile sunt organizate într-o grilă modernă pe 3 coloane egale (`1fr`), fără a folosi tehnici învechite precum `float`.
* **Spațiere Uniformă**: Utilizează proprietatea `gap: 1rem` pentru a asigura o distanță egală și curată între elemente.
* **Design Responsiv (Mobile-First Ready)**: Include un `@media query` care transformă automat grila într-o singură coloană pe ecranele cu lățimea mai mică de `600px`.

## 🚀 Cum se utilizează

1. **Integrare HTML**: Copiază blocul `<section id="galerie">...</section>` din `index.html` și inserează-l în interiorul tag-ului `<main>` al paginii tale, imediat după secțiunea `<section id="despre">`.
2. **Integrare CSS**: Adaugă regulile din `style.css` în foaia ta principală de stiluri (asigură-te că fișierul CSS este corect conectat în `<head>`-ul documentului HTML).
3. **Personalizare Imagini**: Înlocuiește link-urile placeholder (`https://placehold.co/600x400`) cu căile către imaginile tale reale și actualizează atributele `alt` pentru o mai bună accesibilitate și SEO.
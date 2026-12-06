{\rtf1\ansi\ansicpg1252\cocoartf2869
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 // Dutch Corner - script.js\
// This file runs on every page, so we check that an element exists before using it.\
\
// ---------- Part 1: Mobile menu toggle ----------\
const menuButton = document.getElementById("menu-button");\
const navLinks = document.getElementById("nav-links");\
\
menuButton.addEventListener("click", function () \{\
    // Adds the class "open" if missing, removes it if present\
    navLinks.classList.toggle("open");\
\});\
\
\
// ---------- Part 2: Testimonial slider (home page only) ----------\
const quoteText = document.getElementById("quote-text");\
const quoteName = document.getElementById("quote-name");\
const nextButton = document.getElementById("next-button");\
\
if (quoteText !== null) \{\
    const testimonials = [\
        \{\
            quote: "Ordered from Dutch Corner, and the waffles were amazing! Crispy, warm, and loaded with chocolate. Great packaging and quick delivery. Definitely my new favorite for dessert!",\
            name: "Mubeeen"\
        \},\
        \{\
            quote: "Just tried Dutch Corner, and it was fantastic! The waffles were perfectly crispy, and the toppings were spot on. Delivery was quick, and everything arrived fresh. Highly recommend for dessert lovers!",\
            name: "Swathi"\
        \},\
        \{\
            quote: "Dutch Corner nailed it! The waffles were warm, crispy, and full of flavor. Delivery was fast, and the packaging kept everything intact. Can't wait to order again!",\
            name: "Deepak"\
        \},\
        \{\
            quote: "Ordered from Dutch Corner, and it was a treat! The waffles were delicious and arrived fresh. Great service and perfect for satisfying sweet cravings!",\
            name: "Ayesha"\
        \}\
    ];\
\
    let currentIndex = 0;\
\
    // Shows the testimonial at the current index\
    function showTestimonial() \{\
        quoteText.textContent = testimonials[currentIndex].quote;\
        quoteName.textContent = `- $\{testimonials[currentIndex].name\}`;\
    \}\
\
    // Moves to the next one. The % makes it go back to 0 after the last one.\
    function nextTestimonial() \{\
        currentIndex = (currentIndex + 1) % testimonials.length;\
        showTestimonial();\
    \}\
\
    // Changes automatically every 5 seconds\
    setInterval(nextTestimonial, 5000);\
\
    // Also changes when the Next button is clicked\
    nextButton.addEventListener("click", nextTestimonial);\
\}\
\
\
// ---------- Part 3: Contact form check (contact page only) ----------\
const checkButton = document.getElementById("check-button");\
\
if (checkButton !== null) \{\
    const contactForm = document.getElementById("contact-form");\
    const sendButton = document.getElementById("send-button");\
    const formMessage = document.getElementById("form-message");\
\
    checkButton.addEventListener("click", function () \{\
        const nameValue = document.getElementById("name").value.trim();\
        const phoneValue = document.getElementById("phone").value.trim();\
        const emailValue = document.getElementById("email").value.trim();\
        let errorText = "";\
\
        if (nameValue.length < 2) \{\
            errorText = "Please enter your name (at least 2 letters).";\
        \} else if (phoneValue.length !== 10 || !(parseInt(phoneValue) > 999999999)) \{\
            errorText = "Please enter a 10-digit phone number using numbers only.";\
        \} else if (emailValue.indexOf("@") === -1) \{\
            errorText = "Please enter a valid email address.";\
        \}\
\
        if (errorText !== "") \{\
            // Something is wrong: show the error and keep the Send button hidden\
            formMessage.textContent = errorText;\
            formMessage.classList.remove("success");\
            formMessage.classList.add("error");\
            sendButton.classList.add("hidden");\
        \} else \{\
            // All good: show a message and reveal the Send button\
            formMessage.textContent = "Your details look good. Now press Send Inquiry.";\
            formMessage.classList.remove("error");\
            formMessage.classList.add("success");\
            sendButton.classList.remove("hidden");\
        \}\
    \});\
\
    // When the form is sent, show a short message\
    contactForm.addEventListener("submit", function () \{\
        formMessage.textContent = "Opening your email app...";\
    \});\
\}}
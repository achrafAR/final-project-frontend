# Rafting Lebanon: Website

A website for booking rafting trips in Lebanon. Visitors can browse the offers, see the gallery, read and leave reviews, add trips to their booking, and get a confirmation email when an order is confirmed.

Backend API: [final-project-training-backend](https://github.com/achrafAR/final-project-training-backend)

## Pages

| Page | What you can do |
| --- | --- |
| Home | see the welcome section, popular activities, videos and reviews |
| Offers | browse all rafting offers |
| Offer details | see one offer and add it to your booking |
| My booking | review your booked trips and confirm the order |
| Gallery | browse photos from past trips |
| About us | read about the team, mission and values |
| Contact us | send a message through the contact form |
| Login / Sign up | create an account and log in |

## Tech

- **React** with **React Router**
- **Axios** to call the backend API
- **EmailJS** for the contact form and the order confirmation email
- **Swiper** and **React Slick** for the image carousels
- **Font Awesome** and **React Icons**

## Run it locally

```bash
npm install
npm start
```

The site opens on `http://localhost:3000`. It reads its content from the backend API at `raftinglb.onrender.com`. To use a backend running on your own computer, replace that address in the code with `http://localhost:5000`.

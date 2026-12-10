# 🎄 Advent of Cyber 2026: Day 7, Home (Page) Alone

> Learn how the web works and meet new AoC characters along the way.

**Topics:** HTML · CSS · JavaScript · DNS · HTTP requests and responses · Status codes

---

## 📖 Overview

On Day 6, McSkidy used an LLM to investigate the phishing email that sent Wareville on "holiday". Today the focus moves to the suspicious link inside it:

```text
https://tbfc-holiday-2026.thm/confirm
```

The attackers had already disabled the site, but McSkidy saved a copy in the TBFC office. By taking the site apart, we learn how a web page is built and how a browser reaches it.

**Learning objectives**

- Learn the building blocks of a web page: HTML, CSS and JS
- Explore how the World Wide Web works behind the scenes
- Investigate the URL and get closer to uncovering the AoC mystery

## 🧰 Setup

Click **View Site**. The lab has three tabs:

| Tab | What it shows |
|---|---|
| 1. The page | What email recipients saw after clicking the link (a "TBFC Holiday Gift Portal" form asking for a system password) |
| 2. The Code | The HTML the browser builds the page from |
| 3. The Request | The HTTP request and response (used in Task 3) |

---

## 🧱 Task 2: How a web page is made

### The purpose of the phishing page

When a user clicked **Confirm**, everything they entered was sent to the site's owners: the tools employees use, the security software installed, and their roles. The attackers were collecting confidential information about Wareville and TBFC to prepare for the attack.

### The three building blocks

| Language | Role | Example |
|---|---|---|
| **HTML** (HyperText Markup Language) | Structure: text blocks, buttons, images, wrapped in tags | `<h2>`, `<p>`, `<img>` |
| **CSS** (Cascading Style Sheets) | Style: colours, fonts, sizes, alignment, backgrounds | `h2 { color: red; }` |
| **JavaScript** | Interactivity: animations, pop-ups, notifications | Needed by complex apps, not by a simple phishing form |

**Page structure.** The whole page sits inside `<html>`, which contains two parts:

- `<head>`: title, styles and scripts
- `<body>`: what you actually see on the page

**Styling.** CSS goes in a `<style>` tag in the head. In the demo, the rules set the page background, centred text, a font and a red heading colour:

```css
body {
  background-color: #f0f4f8;   /* a light blue, in hex */
  text-align: center;
  font-family: "Comic Sans MS", cursive;
  max-width: 600px;
  margin: 40px auto;
}
h2 { color: red; }
```

I recommend trying this yourself: save the example as `webpage.html` and open it in your browser.

---

## 🌐 Task 3: The GET Bandits and their site

### Meet the GET Bandits

**Echo** (green) and **Techo** (red) are a duo specialising in web applications and cyber attacks. They are believed to be behind the phishing email, the website and the whole operation.

### From URL to page

Before a browser can fetch a page, it has to locate the website:

1. You open `https://tbfc-holiday-2026.thm/confirm`.
2. **DNS** resolves the domain `tbfc-holiday-2026.thm` into an IP address, `10.10.87.42`.
3. The browser connects to that IP address.
4. It requests the page `/confirm` using **HTTP**.
5. The server responds with the page content (HTML, CSS and JavaScript).

DNS exists because machines only understand IP addresses, and it runs every time you open a website. **HTTPS** works the same way as HTTP, but the traffic is encrypted.

### HTTP methods

| Method | Used when |
|---|---|
| `GET` | You simply open a page |
| `POST` | You log in, send a form, add a comment |
| `DELETE` | You delete a comment, user and so on |

In this case, opening the phishing page made a **GET** request. Clicking "Claim My Gift" made a **POST** request that sent the victim's data to the same server.

### Headers and status codes

The browser sends **headers** with each request. For example, `User-Agent` describes the browser and operating system. The server answers with its own headers, the data and a **status code**:

| Code | Meaning |
|---|---|
| `200` | OK |
| `404` | Not Found |

Status codes show whether a login worked and are useful for monitoring attacks, which later days will cover.

### Evidence from the third tab (The Request)

| Item | Finding |
|---|---|
| Server IP for `tbfc-holiday-2026.thm` | `10.10.87.42` |
| Request method | `GET` |
| `User-Agent` header | `Mozilla/5.0` |
| Response status code | `200` |

---

## ✅ Answers

<details>
<summary>⚠️ Spoilers: click to reveal</summary>

| Question | Answer |
|---|---|
| Language that defines page structure and uses tags like `<p>` | `HTML` |
| Hex value of the demo page's background | `#f0f4f8` |
| Language used for animation and interactivity | `JavaScript` |
| IP address of `tbfc-holiday-2026.thm` | `10.10.87.42` |
| User-Agent header the browser provided | `Mozilla/5.0` |
| Status code returned by the web server | `200` |

</details>

This room has no flag.

---

## 🧠 Key Takeaways

- **A page is HTML + CSS + JavaScript.** Viewing the source of a suspicious page shows exactly what it asks users for and where the data goes.
- **Phishing pages are simple.** A basic credential-harvesting form needs no JavaScript.
- **DNS turns names into IP addresses,** so a domain can lead you to the server behind an attack.
- **GET reads and POST sends.** In a phishing page, the POST request is the moment the victim's data leaves.
- **Status codes tell a story.** `200` means the server answered successfully, so the phishing page was live when the request was captured.
- **HTTPS isn't a sign of trust.** It only means the traffic is encrypted, and a phishing site can use it too.
- **Domain names matter.** The attackers' domain looks official, but only the exact domain a link points to counts.

## 🔗 What's Next

Later days will return to HTTP, using status codes and requests to detect attacks.

---

*Writeup for learning purposes, based on a TryHackMe Advent of Cyber 2026 lab.*

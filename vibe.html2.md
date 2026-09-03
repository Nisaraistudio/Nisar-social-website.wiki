Yes. Below are the 3 drop-in files. Put vibe.html in the project root and the CSS/JS files inside assets/.

1. vibe.html

<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="description" content="Nisar Social Vibe — discover, create and engage with creator posts.">
  <meta name="theme-color" content="#07111f">
  <title>Vibe — Nisar Social</title>
  <link rel="stylesheet" href="assets/vibe.css">
</head><body><header class="topbar">
  <nav class="nav" aria-label="Primary navigation"><a class="brand" href="index.html">
  Nisar<span>Social</span>
</a>

<div class="navlinks">
  <a href="index.html">Home</a>
  <a class="active" href="vibe.html" aria-current="page">Vibe</a>
  <a href="articles.html">Articles</a>
  <a href="create.html">Create</a>
  <a href="profile.html">Profile</a>
  <a href="affiliate.html">Affiliate</a>
</div>

<a class="create-btn" href="#composer">
  Create Post
</a>

  </nav>  <div class="mobile-nav" aria-label="Mobile navigation">
    <a href="index.html">Home</a>
    <a class="active" href="vibe.html" aria-current="page">Vibe</a>
    <a href="articles.html">Articles</a>
    <a href="create.html">Create</a>
    <a href="profile.html">Profile</a>
  </div>
</header><main class="layout"><section class="feed-column" aria-labelledby="vibe-title">  <div class="page-head">
    <div>
      <p class="eyebrow">Community Feed</p>
      <h1 id="vibe-title">Vibe</h1>
      <p class="sub">
        Share ideas, discover creators and keep the conversation moving.
      </p>
    </div><button
  class="icon-btn"
  id="refreshBtn"
  type="button"
  aria-label="Refresh feed"
  title="Refresh feed">
  ↻
</button>

  </div>  <!-- POST COMPOSER -->  <section
    class="composer card"
    id="composer"
    aria-labelledby="composer-title"><div class="avatar avatar-you" aria-hidden="true">
  MN
</div>

<div class="composer-body">

  <h2 id="composer-title">
    What are you building?
  </h2>

  <form id="postForm">

    <label class="sr-only" for="postText">
      Write your post
    </label>

    <textarea
      id="postText"
      maxlength="500"
      required
      rows="4"
      placeholder="Share an update, idea, question or lesson..."></textarea>

    <div class="composer-tools">

      <div class="counter">
        <span id="charCount">0</span>/500
      </div>

      <div class="composer-actions">
        <button
          class="secondary-btn"
          type="button"
          id="clearPost">
          Clear
        </button>

        <button
          class="primary-btn"
          type="submit">
          Publish
        </button>
      </div>

    </div>

  </form>

</div>

  </section>  <!-- FEED FILTERS -->  <div
    class="feed-toolbar card"
    role="tablist"
    aria-label="Feed filters"><button
  class="filter active"
  role="tab"
  aria-selected="true"
  data-filter="for-you">
  For You
</button>

<button
  class="filter"
  role="tab"
  aria-selected="false"
  data-filter="following">
  Following
</button>

<button
  class="filter"
  role="tab"
  aria-selected="false"
  data-filter="latest">
  Latest
</button>

  </div>  <!-- FEED -->  <div
    id="feed"
    class="feed"
    aria-live="polite">
  </div>  <!-- EMPTY STATE -->  <div
    id="emptyState"
    class="empty card"
    hidden><div class="empty-icon">✦</div>

<h2>No posts here yet</h2>

<p>
  Be the first creator to start the conversation.
</p>

<button
  class="primary-btn"
  type="button"
  id="emptyCreate">
  Create a post
</button>

  </div></section><!-- SIDEBAR --><aside
  class="sidebar"
  aria-label="Vibe sidebar">  <!-- TRENDING -->  <section class="card side-card"><div class="side-title">
  <h2>Trending</h2>
  <span>Live</span>
</div>

<div id="trending"></div>

  </section>  <!-- CREATORS -->  <section class="card side-card"><div class="side-title">
  <h2>Suggested creators</h2>
</div>

<div id="creators"></div>

  </section>  <!-- GUIDELINES -->  <section class="card side-card"><h2>Vibe guidelines</h2>

<ul class="guidelines">
  <li>Keep discussions useful and respectful.</li>
  <li>Share original ideas and practical lessons.</li>
  <li>Disclose promotional or affiliate content.</li>
</ul>

  </section></aside></main><div
  id="toast"
  class="toast"
  role="status"
  aria-live="polite"
  hidden>
</div><script src="assets/vibe.js"></script></body>
</html>2. assets/vibe.css

:root {
--bg: #07111f;
--panel: #0d1b2e;
--panel-2: #10243b;
--text: #eef6ff;
--muted: #9db0c7;
--line: #203650;
--brand: #38bdf8;
--brand-2: #8b5cf6;
--good: #34d399;
--danger: #fb7185;
--radius: 18px;
--shadow: 0 18px 55px #0005;
}

* {
  box-sizing: border-box;
  }

html {
scroll-behavior: smooth;
}

body {
margin: 0;
background:
radial-gradient(
circle at 15% 0,
#123354 0,
transparent 32%
),
var(--bg);
color: var(--text);
font-family:
Inter,
ui-sans-serif,
system-ui,
-apple-system,
BlinkMacSystemFont,
"Segoe UI",
sans-serif;
}

a {
color: inherit;
text-decoration: none;
}

button,
textarea {
font: inherit;
}

button {
cursor: pointer;
}

.sr-only {
position: absolute;
width: 1px;
height: 1px;
padding: 0;
margin: -1px;
overflow: hidden;
clip: rect(0, 0, 0, 0);
white-space: nowrap;
border: 0;
}

/* NAVIGATION */

.topbar {
position: sticky;
top: 0;
z-index: 50;
background: #07111fe8;
backdrop-filter: blur(18px);
border-bottom: 1px solid var(--line);
}

.nav {
max-width: 1180px;
min-height: 70px;
margin: auto;
padding: 0 18px;

display: flex;
align-items: center;
gap: 18px;
}

.brand {
font-size: 21px;
font-weight: 950;
letter-spacing: -0.8px;
white-space: nowrap;
}

.brand span {
color: var(--brand);
}

.navlinks {
flex: 1;

display: flex;
justify-content: center;
gap: 4px;
}

.navlinks a,
.mobile-nav a {
padding: 9px 11px;
border-radius: 10px;
color: var(--muted);
font-size: 14px;
}

.navlinks a:hover,
.navlinks a.active,
.mobile-nav a.active {
background: #ffffff0c;
color: #fff;
}

.create-btn {
padding: 10px 15px;
border-radius: 11px;

background:
linear-gradient(
135deg,
var(--brand),
var(--brand-2)
);

color: #04111e;
font-weight: 850;
}

.mobile-nav {
display: none;

overflow-x: auto;
padding: 8px 12px;

border-top: 1px solid var(--line);
gap: 3px;
}

.mobile-nav a {
white-space: nowrap;
}

/* LAYOUT */

.layout {
max-width: 1180px;
margin: auto;
padding: 34px 18px 80px;

display: grid;
grid-template-columns:
minmax(0, 1fr)
330px;

gap: 22px;
}

.page-head {
display: flex;
align-items: center;
justify-content: space-between;

margin-bottom: 18px;
}

.eyebrow {
margin: 0 0 5px;

color: var(--brand);

font-size: 12px;
font-weight: 900;

letter-spacing: 1.5px;
text-transform: uppercase;
}

h1 {
margin: 0;

font-size: 42px;
letter-spacing: -1.5px;
}

h2,
h3,
p {
margin-top: 0;
}

.sub {
margin: 8px 0 0;

color: var(--muted);
line-height: 1.55;
}

/* CARDS */

.card {
background:
linear-gradient(
180deg,
#10243bdd,
#0b1728dd
);

border: 1px solid var(--line);
border-radius: var(--radius);

box-shadow: var(--shadow);
}

/* BUTTONS */

.icon-btn {
width: 42px;
height: 42px;

border: 1px solid var(--line);
border-radius: 12px;

background: #ffffff08;
color: #fff;

font-size: 22px;
}

.icon-btn:hover {
border-color: #3b6389;
}

.primary-btn,
.secondary-btn {
padding: 9px 14px;
border-radius: 11px;
font-weight: 800;
}

.primary-btn {
min-width: 92px;

border: 0;

background:
linear-gradient(
135deg,
var(--brand),
var(--brand-2)
);

color: #04111e;
}

.secondary-btn {
border: 1px solid var(--line);
background: #ffffff08;
color: #fff;
}

.primary-btn:disabled {
opacity: 0.45;
cursor: not-allowed;
}

/* AVATAR */

.avatar {
width: 46px;
height: 46px;

flex: 0 0 auto;

display: grid;
place-items: center;

border-radius: 50%;

background:
linear-gradient(
135deg,
var(--brand-2),
var(--brand)
);

color: #06101c;
font-weight: 950;
}

/* COMPOSER */

.composer {
display: grid;
grid-template-columns: auto 1fr;

gap: 14px;

padding: 20px;
margin-bottom: 14px;
}

.composer-body h2 {
margin: 4px 0 12px;

font-size: 16px;
}

textarea {
width: 100%;

min-height: 110px;

resize: vertical;

padding: 13px;

border: 1px solid var(--line);
border-radius: 13px;

outline: 0;

background: #071321;
color: #fff;

line-height: 1.55;
}

textarea:focus {
border-color: var(--brand);
box-shadow: 0 0 0 3px #38bdf81a;
}

.composer-tools {
display: flex;
align-items: center;
justify-content: space-between;

margin-top: 10px;
}

.counter {
color: var(--muted);
font-size: 12px;
}

.composer-actions {
display: flex;
gap: 8px;
}

/* FILTERS */

.feed-toolbar {
display: flex;

padding: 5px;
margin-bottom: 14px;
}

.filter {
flex: 1;

padding: 11px;

border: 0;
border-radius: 12px;

background: transparent;
color: var(--muted);

font-weight: 800;
}

.filter:hover,
.filter.active {
background: #ffffff0b;
color: #fff;
}

/* POSTS */

.post {
padding: 20px;
margin-bottom: 14px;
}

.post-head {
display: flex;
align-items: flex-start;

gap: 12px;
}

.post-meta {
flex: 1;
min-width: 0;
}

.post-name {
font-weight: 900;
}

.post-time {
margin-top: 2px;

color: var(--muted);
font-size: 12px;
}

.post-menu {
padding: 2px 7px;

border: 0;
background: transparent;

color: var(--muted);

font-size: 20px;
}

.post-body {
margin: 14px 0 4px;

line-height: 1.7;

white-space: pre-wrap;
overflow-wrap: anywhere;
}

.tags {
display: flex;
flex-wrap: wrap;

gap: 5px;

margin-top: 11px;
}

.tag {
display: inline-block;

padding: 5px 8px;

border-radius: 999px;

background: #ffffff0a;
color: #a9dfff;

font-size: 11px;
font-weight: 800;
}

.post-actions {
display: flex;
flex-wrap: wrap;
gap: 7px;

margin-top: 16px;
padding-top: 12px;

border-top: 1px solid var(--line);
}

.action {
padding: 8px 10px;

border: 1px solid transparent;
border-radius: 10px;

background: transparent;
color: var(--muted);
}

.action:hover {
background: #ffffff08;
color: #fff;
}

.action.liked {
color: #ff9ab0;
}

/* SIDEBAR */

.sidebar {
display: flex;
flex-direction: column;
gap: 14px;
}

.side-card {
padding: 19px;
}

.side-card h2 {
margin: 0;

font-size: 16px;
}

.side-title {
display: flex;
align-items: center;
justify-content: space-between;

margin-bottom: 13px;
}

.side-title span {
color: var(--good);

font-size: 10px;
font-weight: 900;

text-transform: uppercase;
}

.trend {
display: flex;
align-items: center;
justify-content: space-between;

padding: 11px 0;

border-bottom: 1px solid var(--line);
}

.trend:last-child {
border: 0;
}

.trend b {
display: block;
font-size: 14px;
}

.trend small {
color: var(--muted);
}

.creator {
display: flex;
align-items: center;

gap: 10px;

padding: 9px 0;
}

.creator-info {
flex: 1;
min-width: 0;
}

.creator-info b {
display: block;
font-size: 14px;
}

.creator-info small {
color: var(--muted);
}

.follow-btn {
padding: 6px 9px;

border: 1px solid var(--line);
border-radius: 9px;

background: #ffffff08;
color: #fff;

font-size: 12px;
font-weight: 800;
}

.follow-btn.following {
border-color: #34d39966;
color: #9effd4;
}

.guidelines {
margin: 12px 0 0;
padding-left: 19px;

color: var(--muted);

font-size: 13px;
line-height: 1.7;
}

/* EMPTY */

.empty {
padding: 45px 20px;

text-align: center;
}

.empty-icon {
color: var(--brand);
font-size: 35px;
}

.empty p {
color: var(--muted);
}

/* TOAST */

.toast {
position: fixed;
right: 18px;
bottom: 18px;

z-index: 100;

padding: 12px 15px;

border: 1px solid var(--line);
border-radius: 12px;

background: #14283f;

box-shadow: var(--shadow);
}

/* ACCESSIBILITY */

:focus-visible {
outline: 3px solid #38bdf880;
outline-offset: 2px;
}

/* TABLET */

@media (max-width: 900px) {

.layout {
grid-template-columns: 1fr;
}

.sidebar {
display: grid;
grid-template-columns: 1fr 1fr;
}

}

/* MOBILE */

@media (max-width: 700px) {

.navlinks {
display: none;
}

.mobile-nav {
display: flex;
}

.layout {
padding: 25px 12px 60px;
}

h1 {
font-size: 36px;
}

.sub {
font-size: 14px;
}

.sidebar {
display: flex;
}

}

/* SMALL MOBILE */

@media (max-width: 480px) {

.create-btn {
display: none;
}

.composer {
padding: 15px;
}

.post {
padding: 16px;
}

.action {
padding: 7px 8px;
}

}3. assets/vibe.js

(() => {
"use strict";

/*

* Nisar Social Vibe
* 
* Prototype storage:
* nisar_social_vibe_posts_v1
* nisar_social_following_v1
* 
* Production migration:
* Replace LocalStorage persistence with Firestore/API calls.
* Never trust client-side authorization or counters.
  */

const STORAGE_KEY = "nisar_social_vibe_posts_v1";
const FOLLOW_KEY = "nisar_social_following_v1";

const seedPosts = [
{
id: "seed-1",
author: "Muhammad Nisar",
initials: "MN",
role: "AI · Digital Creator",
time: "Today",
text:
"Building a cleaner home for creators: publish, collaborate and grow without the clutter.",
tags: ["AI", "BUILD IN PUBLIC"],
likes: 18,
comments: 4,
shares: 2,
liked: false,
following: true
},
{
id: "seed-2",
author: "Ayesha Khan",
initials: "AK",
role: "Product Designer",
time: "2h",
text:
"Small UX improvements compound. Today I removed three unnecessary steps from a creator workflow.",
tags: ["UX", "PRODUCT"],
likes: 31,
comments: 8,
shares: 5,
liked: false,
following: false
},
{
id: "seed-3",
author: "Hamza R.",
initials: "HR",
role: "Web Developer",
time: "5h",
text:
"What is one boring process in your work that you would automate first?",
tags: ["AUTOMATION", "WEB"],
likes: 12,
comments: 9,
shares: 1,
liked: false,
following: true
}
];

const trending = [
["#AIStudio", "2.4K posts"],
["#BuildInPublic", "1.8K posts"],
["#Creators", "1.2K posts"],
["#WebDevelopment", "940 posts"]
];

const creators = [
["Sarah Ahmed", "Content Strategist", "SA"],
["Ali Raza", "Software Engineer", "AR"],
["Noor Fatima", "Visual Creator", "NF"]
];

const $ = selector =>
document.querySelector(selector);

const escapeHTML = value =>
String(value ?? "").replace(
/[&<>"']/g,
character =>
({
"&": "&",
"<": "<",
">": ">",
'"': """,
"'": "'"
})[character]
);

/* STORAGE */

function loadPosts() {
try {
const raw = localStorage.getItem(STORAGE_KEY);

  if (!raw) {
    return [...seedPosts];
  }

  const parsed = JSON.parse(raw);

  return Array.isArray(parsed)
    ? parsed
    : [...seedPosts];

} catch {
  return [...seedPosts];
}

}

function savePosts(posts) {
try {
localStorage.setItem(
STORAGE_KEY,
JSON.stringify(posts)
);

  return true;

} catch {
  showToast(
    "Unable to save locally. Browser storage may be unavailable."
  );

  return false;
}

}

function loadFollowing() {
try {
const value =
JSON.parse(
localStorage.getItem(FOLLOW_KEY) || "[]"
);

  return Array.isArray(value)
    ? value
    : [];

} catch {
  return [];
}

}

function saveFollowing(list) {
try {
localStorage.setItem(
FOLLOW_KEY,
JSON.stringify(list)
);
} catch {
// Non-critical local persistence failure.
}
}

let posts = loadPosts();
let currentFilter = "for-you";
let following = loadFollowing();

/* SIDEBAR */

function renderTrending() {

$("#trending").innerHTML =
  trending
    .map(
      ([name, count], index) => `
        <div class="trend">

          <span>
            <b>${escapeHTML(name)}</b>
            <small>${escapeHTML(count)}</small>
          </span>

          <small>
            0${index + 1}
          </small>

        </div>
      `
    )
    .join("");

}

function renderCreators() {

$("#creators").innerHTML =
  creators
    .map(
      ([name, role, initials]) => {

        const isFollowing =
          following.includes(name);

        return `
          <div class="creator">

            <div class="avatar">
              ${escapeHTML(initials)}
            </div>

            <div class="creator-info">
              <b>${escapeHTML(name)}</b>
              <small>${escapeHTML(role)}</small>
            </div>

            <button
              class="follow-btn ${
                isFollowing ? "following" : ""
              }"
              data-follow="${escapeHTML(name)}"
              type="button">

              ${
                isFollowing
                  ? "Following"
                  : "Follow"
              }

            </button>

          </div>
        `;
      }
    )
    .join("");

}

/* FEED */

function filteredPosts() {

let result = [...posts];

if (currentFilter === "following") {

  result =
    result.filter(
      post =>
        post.following ||
        post.author === "Muhammad Nisar" ||
        following.includes(post.author)
    );

}

if (currentFilter === "latest") {
  result.reverse();
}

return result;

}

function postHTML(post) {

const tags =
  (post.tags || [])
    .map(
      tag =>
        `<span class="tag">${escapeHTML(tag)}</span>`
    )
    .join("");

return `
  <article
    class="post card"
    data-id="${escapeHTML(post.id)}">

    <div class="post-head">

      <div class="avatar">
        ${escapeHTML(post.initials || "NS")}
      </div>

      <div class="post-meta">

        <div class="post-name">
          ${escapeHTML(post.author)}
        </div>

        <div class="post-time">
          ${escapeHTML(post.role || "Creator")}
          ·
          ${escapeHTML(post.time || "Recently")}
        </div>

      </div>

      <button
        class="post-menu"
        type="button"
        data-action="menu"
        aria-label="Post options">
        ⋯
      </button>

    </div>

    <div class="post-body">
      ${escapeHTML(post.text)}
    </div>

    <div class="tags">
      ${tags}
    </div>

    <div class="post-actions">

      <button
        class="action ${
          post.liked ? "liked" : ""
        }"
        type="button"
        data-action="like"
        aria-label="${
          post.liked
            ? "Unlike post"
            : "Like post"
        }">

        ♡
        <span class="count">
          ${post.likes || 0}
        </span>

      </button>

      <button
        class="action"
        type="button"
        data-action="comment">

        Comment
        <span class="count">
          ${post.comments || 0}
        </span>

      </button>

      <button
        class="action"
        type="button"
        data-action="share">

        Share
        <span class="count">
          ${post.shares || 0}
        </span>

      </button>

    </div>

  </article>
`;

}

function renderFeed() {

const feed = $("#feed");

const list = filteredPosts();

feed.innerHTML =
  list.map(postHTML).join("");

$("#emptyState").hidden =
  list.length !== 0;

}

/* UI */

function showToast(message) {

const toast = $("#toast");

toast.textContent = message;

toast.hidden = false;

clearTimeout(showToast.timer);

showToast.timer =
  setTimeout(() => {
    toast.hidden = true;
  }, 2200);

}

function updateCounter() {

const count =
  $("#postText").value.length;

$("#charCount").textContent =
  count;

}

function publishPost(text) {

const clean =
  text.trim();

if (!clean) {
  showToast("Write something before publishing.");
  return;
}

const newPost = {

  id:
    `local-${Date.now()}-${Math.random()
      .toString(36)
      .slice(2, 8)}`,

  author: "Muhammad Nisar",
  initials: "MN",
  role: "AI · Digital Creator",
  time: "Just now",

  text: clean,

  tags: ["NEW"],

  likes: 0,
  comments: 0,
  shares: 0,

  liked: false,
  following: true

};

posts.unshift(newPost);

if (savePosts(posts)) {

  $("#postText").value = "";

  updateCounter();

  renderFeed();

  showToast(
    "Post published to your local Vibe feed."
  );

  window.location.hash = "";

}

}

/* COMPOSER */

$("#postText")
.addEventListener(
"input",
updateCounter
);

$("#postForm")
.addEventListener(
"submit",
event => {

    event.preventDefault();

    publishPost(
      $("#postText").value
    );

  }
);

$("#clearPost")
.addEventListener(
"click",
() => {

    $("#postText").value = "";

    updateCounter();

    $("#postText").focus();

  }
);

$("#emptyCreate")
.addEventListener(
"click",
() => {
$("#postText").focus();
}
);

/* FILTERS */

document
.querySelectorAll(".filter")
.forEach(button => {

  button.addEventListener(
    "click",
    () => {

      document
        .querySelectorAll(".filter")
        .forEach(item => {

          const selected =
            item === button;

          item.classList.toggle(
            "active",
            selected
          );

          item.setAttribute(
            "aria-selected",
            selected
              ? "true"
              : "false"
          );

        });

      currentFilter =
        button.dataset.filter;

      renderFeed();

    }
  );

});

/* POST ACTIONS */

$("#feed")
.addEventListener(
"click",
event => {

    const button =
      event.target.closest(
        "[data-action]"
      );

    if (!button) return;

    const post =
      button.closest(".post");

    if (!post) return;

    const id =
      post.dataset.id;

    const item =
      posts.find(
        post => post.id === id
      );

    if (!item) return;


    switch (button.dataset.action) {

      case "like":

        item.liked =
          !item.liked;

        item.likes =
          Math.max(
            0,
            (item.likes || 0) +
              (item.liked ? 1 : -1)
          );

        savePosts(posts);
        renderFeed();

        break;


      case "comment":

        item.comments =
          (item.comments || 0) + 1;

        savePosts(posts);
        renderFeed();

        showToast(
          "Comment action recorded locally. Connect Firebase for real comments."
        );

        break;


      case "share":

        item.shares =
          (item.shares || 0) + 1;

        savePosts(posts);
        renderFeed();

        if (
          navigator.clipboard
        ) {

          navigator.clipboard
            .writeText(
              `${item.author}: ${item.text}`
            )
            .catch(() => {});

        }

        showToast(
          "Post copied/shared locally."
        );

        break;


      case "menu":

        showToast(
          "Production backend should provide reporting and moderation."
        );

        break;

    }

  }
);

/* FOLLOW */

$("#creators")
.addEventListener(
"click",
event => {

    const button =
      event.target.closest(
        "[data-follow]"
      );

    if (!button) return;

    const name =
      button.dataset.follow;

    if (following.includes(name)) {

      following =
        following.filter(
          item => item !== name
        );

    } else {

      following.push(name);

    }

    saveFollowing(following);

    renderCreators();

    showToast(
      following.includes(name)
        ? `Following ${name}`
        : `Unfollowed ${name}`
    );

  }
);

/* REFRESH */

$("#refreshBtn")
.addEventListener(
"click",
() => {

    renderFeed();

    showToast(
      "Feed refreshed."
    );

  }
);

/* INITIAL RENDER */

renderTrending();
renderCreators();
renderFeed();
updateCounter();

})();Drop-in structure:

nisar-social/
├── vibe.html                 ← replace existing file
└── assets/
    ├── vibe.css              ← add/replace
    └── vibe.js               ← add/replace

This version deliberately keeps LocalStorage as the prototype persistence layer. For production, the same UI can be wired to Firebase Auth + Firestore + Storage + Cloud Functions, with server-side authorization, validation, rate limiting, moderation and audit logging.
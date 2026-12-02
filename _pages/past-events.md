---
layout: default
title: Past Events
permalink: /past-events/
---

<style>

.events-page {
  padding: 2rem 1rem;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}


/* ---------- Header ---------- */

.events-header {
  margin-bottom: 1.5rem;
}

.events-header h1 {
  font-size: 2.2rem;
  margin-bottom: 0.3rem;
}

.events-header p {
  color: #666;
  font-size: 1rem;
  margin: 0;
}


/* ---------- Grid ---------- */

.events-grid {
  display: grid;
  grid-auto-rows: 1fr;          /* all cards match the tallest one */
  gap: 1.2rem;
}


/* ---------- Card ---------- */

.event-card {
  display: grid;
  grid-template-columns: 340px 1fr;  
  gap: 1.2rem;
  min-height: 220px;                
  border: 1px solid #e6e6e6;
  border-radius: 10px;
  overflow: hidden;
  background: #fff;
  transition: all 0.25s ease;
  cursor: pointer;
}

.event-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 18px rgba(0,0,0,0.08);
}


/* ---------- Image ---------- */

.event-image,
.event-image-placeholder {
  display: block;
  position: relative;
  overflow: hidden;
}

/* image fills the column without making the card taller */
.event-image img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.event-image-placeholder {
  background: #f0f0f0;
}


/* ---------- Body ---------- */

.event-body {
  display: flex;
  flex-direction: column;
  padding: 0.9rem 1rem 0.9rem 0;
}

.event-tags {
  margin-bottom: 0.3rem;
}

.tag {
  display: inline-block;
  background: #f0f0f0;
  color: #555;
  padding: 2px 8px;
  margin-right: 4px;
  border-radius: 999px;
  font-size: 0.7rem;
}

.event-meta {
  font-size: 0.8rem;
  color: #777;
  margin: 0;
  background: transparent !important;
  padding: 0 !important;
}

.event-dates {
  display: block;
  font-weight: 600;
  font-size: 1.25rem;
  line-height: 1.3;
}

.event-location {
  color: #999;
  display: block;
  margin-top: 0.15rem;
}


/* ---------- Title (max 2 lines) ---------- */

.event-title {
  margin: 0.4rem 0 0.3rem;
  font-size: 1.4rem;
  line-height: 1.3;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.event-title a {
  text-decoration: none;
  color: #111;
}

.event-title a:hover {
  text-decoration: underline;
}


/* ---------- Summary (max 2 lines) ---------- */

.event-summary {
  color: #444;
  margin: 0 0 0.6rem;
  font-size: 0.9rem;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}


/* ---------- Buttons ---------- */

.event-button {
  display: inline-block;
  padding: 6px 12px;
  text-decoration: none;
  border-radius: 6px;
  font-size: 0.85rem;
  line-height: 1.2;
  white-space: nowrap;
  transition: all 0.2s ease;
  background: transparent;
  border: 1px solid #111;
  color: #111;
}

.event-button:hover {
  background: #333;
  transform: translateY(-1px);
  color: #ffffff;
}

/* "Find out more" sits at the bottom of the card, left-aligned */
.event-body .event-button {
  margin-top: auto;
  align-self: flex-start;
}

/* "Browse past events" button above the grid */
.button-past {
  display: inline-block;
  margin: 0 0 1.2rem;
}


/* ---------- Mobile ---------- */

@media (max-width: 700px) {
  .events-grid {
    grid-auto-rows: auto;
  }


  .event-image,
  .event-image-placeholder {
    height: 200px;                   
  }



  .event-body {
    padding: 0.9rem;
  }

  .event-body .event-button {
    margin-top: 0.6rem;
  }
}

</style>

<section class="events-page">
  <div class="container">

    <header class="events-header">
      <h1>Past Events</h1>
      <p>Workshops, conferences, and activities involving SHAREing members.</p>
    </header>

    <a class="event-button button-past" href="/events/">
      Browse upcoming events
    </a>

    <div class="events-grid">

{% assign today = "now" | date: "%Y-%m-%d" %}
{% assign sorted_events = site.events | sort: "date" | reverse %}

{% for event in sorted_events %}

  {% assign event_end = event.date | date: "%Y-%m-%d" %}

  {% if event_end <= today %}

    <article class="event-card">

      {% if event.image %}
        <a href="{{ event.url }}" class="event-image">
          <img src="{{ event.image | relative_url }}" alt="{{ event.title }}">
        </a>
      {% else %}
        <div class="event-image-placeholder"></div>
      {% endif %}

      <div class="event-body">

        {% if event.categories %}
          <div class="event-tags">
            {% for category in event.categories %}
              <span class="tag">{{ category }}</span>
            {% endfor %}
          </div>
        {% endif %}

        <div class="event-meta">

          {% if event.start_date %}
            <span class="event-dates">
              {{ event.start_date | date: "%d %b %Y" }}
              {% if event.date != event.start_date %}
                to {{ event.date | date: "%d %b %Y" }}
              {% endif %}
            </span>
          {% else %}
            <span class="event-dates">
              {{ event.date | date: "%d %b %Y" }}
            </span>
          {% endif %}

          {% if event.location %}
            <span class="event-location">
              {{ event.location }}
            </span>
          {% endif %}

        </div>

        <h2 class="event-title">
          <a href="{{ event.url }}">{{ event.title }}</a>
        </h2>

        {% if event.summary %}
          <p class="event-summary">
            {{ event.summary }}
          </p>
        {% endif %}

        <a class="event-button" href="{{ event.url }}">
          Find out more
        </a>

      </div>

    </article>

  {% endif %}

{% endfor %}

    </div>
  </div>
</section>
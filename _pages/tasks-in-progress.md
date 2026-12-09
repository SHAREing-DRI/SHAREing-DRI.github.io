---
permalink: /tasks-in-progress/
title: "Tasks in progress"
layout: splash
classes: wide
---

<style>
/* HEADER */
.assessment-header { text-align: center; margin: 1.5rem 0 2rem; }
.assessment-header h1 { margin: .3rem 0; font-size: 2.1rem; }
.assessment-header p { max-width: 1200px; margin: 1rem auto; color: #555; font-size: .8rem; }

/* GRID */
.tasks-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
  margin-top: 3rem;
}

/* CARD */
.task-card {
  position: relative;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  background: #fff;
  border-top: 4px solid #68246d;
  border-radius: 20px;
  box-shadow: 0 10px 28px rgba(0,0,0,.07);
  color: inherit;
  text-decoration: none;
  transition: transform .25s, box-shadow .25s;
}
.task-card:hover { transform: translateY(-4px); box-shadow: 0 18px 40px rgba(0,0,0,.12); }

.task-new-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  z-index: 5;
  padding: .45rem .85rem;
  border-radius: 999px;
  background: #B906B9;
  color: #fff;
  font-size: .75rem;
  font-weight: 800;
  letter-spacing: .08em;
  text-transform: uppercase;
  box-shadow: 0 4px 12px rgba(0,0,0,.2);
}

.task-main-image { display: block; width: 100%; height: 220px; object-fit: cover; }
.task-content { display: flex; flex-direction: column; flex: 1; padding: 1.4rem; }

.task-card .wp {
  align-self: flex-start;
  margin: 0 0 .6rem;
  padding: .45rem 1rem;
  border-radius: 999px;
  background: rgba(104,36,109,.1);
  border: 1px solid rgba(104,36,109,.2);
  color: #68246d;
  font-size: .78rem;
  font-weight: 700;
  letter-spacing: .08em;
  text-transform: uppercase;
}

.task-card h3 { margin: 0 0 1rem; font-size: 1.15rem; line-height: 1.4; color: #68246d; }

/* LEADERS */
.task-people { display: flex; flex-wrap: wrap; gap: 1rem 1.5rem; margin-top: auto; }
.task-person { display: flex; align-items: center; gap: .8rem; }
.task-profile-pic { width: 52px; height: 52px; flex-shrink: 0; border: 2px solid #f0f0f0; border-radius: 50%; object-fit: cover; }
.task-person-info { display: flex; flex-direction: column; }
.task-person-info .name { font-size: .92rem; font-weight: 600; color: #333; }
.task-person-info .institution { font-size: .8rem; color: #777; }
</style>

<div class="assessment-header">
  <h1>Tasks in Progress</h1>
  <p>
This page showcases the current work taking place within SHAREing. These activities were proposed as solutions to open tasks across the different work packages. Browse the mini-projects currently in progress and <a href='https://shareing-dri.github.io/contact/'>get in touch</a> if you would like to get involved.

If you are interested in contributing similar work, please explore our current <a href='https://shareing-dri.github.io/task-map/'>open tasks and propose your own solution</a>.
  </p>
</div>

<section class="section-wide">
  <div class="tasks-grid">

    {%- comment -%}
      Display order (one pass per group):
        1. added: new-not-funded  -> no badge
        2. added: new             -> "Just funded!" badge
        3. everything else        -> no badge
    {%- endcomment -%}
    {% assign passes = "new-not-funded,new,rest" | split: "," %}

    {% for pass in passes %}
      {% for task in site.tasks %}

        {% if task.added == "new" %}
          {% assign group = "new" %}
        {% elsif task.added == "new-not-funded" %}
          {% assign group = "new-not-funded" %}
        {% else %}
          {% assign group = "rest" %}
        {% endif %}

        {% if task.status == "progress" and group == pass %}

          {%- comment -%} Supports `people:` (list) and the old single `person:` {%- endcomment -%}
          {% assign people = task.people %}
          {% unless people %}
            {% if task.person %}{% assign people = "" | split: "," | push: task.person %}{% endif %}
          {% endunless %}

          <a href="{{ task.url }}" class="task-card">

            {% if group == "new" %}<span class="task-new-badge">Just funded!</span>{% endif %}

            {% if task.image %}
              <img src="{{ task.image }}" alt="{{ task.title }}" loading="lazy" class="task-main-image">
            {% endif %}

            <div class="task-content">
              <p class="wp">{{ task.workpackage }}</p>
              <h3>{{ task.title }}</h3>

              {% if people %}
              <div class="task-people">
                {% for p in people %}
                  <div class="task-person">
                    {% if p.image %}
                      <img src="{{ p.image }}" alt="{{ p.name }}" loading="lazy" class="task-profile-pic">
                    {% endif %}
                    <div class="task-person-info">
                      <div class="name">{{ p.name }}</div>
                      {% if p.institution %}<div class="institution">{{ p.institution }}</div>{% endif %}
                    </div>
                  </div>
                {% endfor %}
              </div>
              {% endif %}
            </div>

          </a>

        {% endif %}
      {% endfor %}
    {% endfor %}

  </div>
</section>
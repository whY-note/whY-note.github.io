---
layout: home
title: Home
description: Homepage of Haowen Yan, including biography, research interests, selected projects, and contact information.
keywords: Haowen Yan, haowen yan, 严浩文, Yan Haowen, yan haowen, yanhaowen, haowenyan, Yhw, yhw, whY, whY-note
image: /assets/images/og-home.png
seo_type: profile
---
<!------------------ About me ------------------>
<section data-aos="fade-up" markdown="1">

# About Me

Hi! I am Haowen Yan, an undergraduate student majoring in Computer Science and Technology at [Sun Yat-Sen University](https://www.sysu.edu.cn/). 
Previously, I was a research intern at [Xspark AI](https://github.com/XsparkAI). I was also privileged to intern at [TEA Lab](https://github.com/TEA-Lab) under the supervision of Prof. [Huazhe Xu](http://hxu.rocks/), where I worked on **teleoperation**. Before that, I was fortunate to be mentored by Prof. [Gang Chen](https://cse.sysu.edu.cn/teacher/Chengang), working on **optimal control and UAV**.

## Research Interests

My research interests mainly include **Embodied AI**, **robotics**, **reinforcement learning** and **world model**. 

My long-term research goal is to develop robotic systems capable of operating in complex and hazardous environments, such as fire or earthquake scenarios, to assist in rescue missions and ultimately benefit society and our humanity.

Feel free to reach out if you are interested in collaboration.

## Beyond Research

Besides research, I am also passionate about:
- ***Chinese calligraphy***: I enjoy the process of practicing Chinese calligraphy, which allows me to slow down, find inner calm, and relax.
- ***Listening to music***: I am a fan of [Leslie Cheung](https://en.wikipedia.org/wiki/Leslie_Cheung), a famous singer and actor in Hong Kong.
- ***Art and design***: I deeply enjoy the process of creating art.

</section>

<!------------------ News ------------------>
<section data-aos="fade-up" markdown="1">

# News

[2026.05.03] The website design has been completed.

<!-- 
v1.3: 
left sidebar and right content can scroll independently, and all content can appear while scroll.

v1.4: 
add image bar at the top of right content

v1.5:
image bar can scroll and add a python file to read all images into the image_bar.yml

v1.6:
layout is center now, and projects finished!

v1.7:
add theme (especially in background)

v1.8:
change the style of project-card background.

v1.9:
footer finish!

v1.10:
SEO finish!

v1.11:
education finish!

v1.12:
Honors finish!

v1.13:
add quote

v1.14:
add theme toggle and all font color, bg color, btn color have been changed

v1.15:
change the style of button

v1.16:
Publication finish!

v1.17:
Contact Me finish!

v1.18:
Add initial blog

v1.19:
Resume finish!

v1.20:
add intro video

v1.21:
loading faster -->

</section>


<!---------- Publications ------------>
<section data-aos="fade-up" markdown="1">

# Publications

<!-- Only show the top 4 -->
{% for publication in site.data.publications limit:4 %}

<div class="publication">

    <img src="{{ publication.image }}" class="publication-img">

    <div class="publication-text">

        <h3>{{ publication.title }}</h3>

        <p>{{ publication.authors }}</p>

        <p>{{ publication.venue }}</p>

        <div class="publication-links">
            <a href="{{ publication.page }}">Page</a>
            <a href="{{ publication.pdf }}">Paper</a>
            <a href="{{ publication.code }}">Code</a>
        </div>

    </div>

</div> 

{% endfor %}

<a href="/publications/" class="more-btn">
    More 
    <span class="arrow">
        &raquo;
    </span>
</a>

</section>


<!---------- Projects ------------>
<section data-aos="fade-up" markdown="1">

# Projects 

<div class="project-grid">

<!-- Only show the top 4 -->
{% for project in site.data.projects limit:4 %}

    <div class="project-card">

    <h3>{{ project.title }}</h3>

    <p>{{ project.description }}</p>

    <div class="project-meta">
        <a class="project-link" href="{{ project.url }}">
            <i class="fa-brands fa-github" aria-hidden="true"></i> 
            Code
        </a>

        <!-- only if project.stars > 0, the number of stars will be shown here -->
        {% if project.stars and project.stars > 0 %}
        <span class="project-stars">
            <i class="fa-solid fa-star" aria-hidden="true"></i>
            {{ project.stars }}
        </span>
        {% endif %}
    </div>

    </div>

{% endfor %}

</div>

<a href="/projects/" class="more-btn">
    More 
    <span class="arrow">
        &raquo;
    </span>
</a>

</section>


<!---------- Honors & Academic Awards ------------>
<section data-aos="fade-up" markdown="1">

# Honors & Academic Awards
<!-- 
<div class="honors-grid">
{% for honor in site.data.honors %}
    <div class="honor-card">
        <img
            src="{{ honor.image }}"
            alt="{{ honor.title }}"
            class="honor-image"
            loading="lazy"
            decoding="async"
            fetchpriority="low"
        >
        <h3 class="honor-title">{{ honor.title }}</h3>
    </div>
{% endfor %}
</div> -->

<ul>
{% for honor in site.data.honors %}
    <li>{{ honor.title | escape }}</li>
{% endfor %}
</ul>

</section>


<!---------- Education ------------>
<section data-aos="fade-up" markdown="1">

# Education

<div class="education-list">
{% for education in site.data.education %}
    <div class="education-card">
        <div class="education-logo-wrapper">
            <img
                src="{{ education.logo }}"
                alt="{{ education.school }} logo"
                class="education-logo"
                loading="lazy"
                decoding="async"
                fetchpriority="low"
            >
        </div>
        <div class="education-content">
            <a href="{{education.website}}" class="education-href">
                <i class="education-school">{{ education.school }}</i>
            </a>
            <p class="education-college"> {{education.degree}} from {{ education.college }}</p>
            <p class="education-period">{{ education.period }}</p>
        </div>
    </div>
{% endfor %}
</div>

</section>


<!---------- Research Experience ------------>
<section data-aos="fade-up" markdown="1">

# Research Experience

<div class="research_experience-list">
{% for research_experience in site.data.research_experience %}
    <div class="research_experience-card">
        <div class="research_experience-logo-wrapper">
            <img
                src="{{ research_experience.logo }}"
                alt="{{ research_experience.place }} logo"
                class="research_experience-logo"
                loading="lazy"
                decoding="async"
                fetchpriority="low"
            >
        </div>
        <div class="research_experience-content">
            <p class="research_experience-place">{{ research_experience.place }}</p>
            <p class="research_experience-job"> 
                <em>{{research_experience.job_title}}</em> - {{ research_experience.job_description }}
            </p>
            <p class="research_experience-period">{{ research_experience.period }}</p>
        </div>
    </div>
{% endfor %}
</div>

</section>

<!---------- Contact Me ------------>
<section data-aos="fade-up" markdown="1">

# Contact Me

I welcome discussions and collaborations related to my research interests. If you would like to exchange ideas or explore potential collaborations, please feel free to contact me.

{% assign profile = site.data.profile %}

Email: {{ profile.email }}

WeChat: [{{ profile.wechat.id }}]({{ profile.wechat.qr_code }})

Github: [{{ profile.github }}]({{ profile.github }})

</section>



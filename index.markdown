---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

title: Gavin Camlin
layout: home
---

<!-- Page header -->

<div id="header_container">
    <div id="item">
        <p>
        Hey, I'm Gavin!<br><br>

        I'm a AAA games engineer. I have experience in gameplay systems, network, porting, and tools engineering. 
        <br><br>
        Currently I work at Toys for Bob as a Software Engineer. Previously a Network Engineer at Unity/Vivox.
        <br><br>
        I also volunteer my time towards organizing Boston Game Dev. 
        </p>
    </div>
    <div id="item">
      <img id="ProfilePic" src="assets\images\profiles\profile_pic.jpg">
    </div>
</div>

<!-- Games -->

<div class="games_container">
<h1> Games and Software </h1> 
{% for game in site.games %}

<div id="game_block">
{% if game.game %}

  <h1>
    <a href="{{ game.store_link }}">
      {{ game.title }} - {{ game.release-date }}
    </a>
  </h1>
  
  <div id="game_info">
    <div class="info_box">
      
      <div id="inf_item">
        <h2> Project Info </h2>
        <ul>
          <li>
            {% assign comp = site.data.companies[game.company] %}
            Company: <strong>{{ comp.Name }}</strong>
          </li>
          <li>
            Engine: <strong>{{ game.engine }}</strong>
          </li>
          <li>
            Dev Time: <strong>{{ game.development-time }}</strong>
          </li>
          <li>
            Role: <strong>{{ game.role }}</strong>
          </li>
        </ul>
      </div>
      
      <div id="inf_item">
        <h2>Platforms</h2>
        <ul>
        {% for plat in game.platforms %}
          <li> 
            {{ plat }}
          </li>
        {% endfor %}
        </ul>
      </div> 

      <div id="inf_item">
        <h2>Responsibilities</h2>
        <ul>
        {% for resp in game.Responsibilities %}
          <li> 
            {{ resp }}
          </li>
        {% endfor %}
        </ul>
      </div>

    </div> <!-- id=info_box -->
    
    <!-- Trailer -->
    <div id="image">
      <iframe width="560" height="315" src="{{ game.trailer }}" title="{{ game.title }} trailer" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>

  </div> <!-- id=game_info -->

  <div>
    <p>
      {{ game.content }}
    </p>
  </div>

  </div> <!-- Game Block -->

{% else %}

  <h1> {{ game.title }} </h1>

  <div id="software_info">

    <div id="software_block">

      <div id="text_item">
        <h2>Project Info:</h2>
        <ul>
          <li> 
            Dev Time: <strong>{{ game.TimeAtComp }}</strong>
          </li>
          <li>
            Role: <strong>{{ game.Role }}</strong>
          </li>
          <li>
            Company: <strong> {{ game.Company }}</strong>
          </li>
        </ul>
      </div> <!-- text_item -->

      <div id="text_item">
        <h2>Tech:</h2>
        <ul>
          {% for tech in game.Tech %}
          <li> 
            {{ tech }}
          </li>
          {% endfor %}
        </ul>
      </div> <!-- text_item -->

      <div id="text_item">
        <h2>Responsibilities:</h2>
        <ul>
          {% for resp in game.Responsibilities %}
          <li> 
            {{ resp }}
          </li>
          {% endfor %}
        </ul>
      </div> <!-- text_item -->

      <div id="text_item">
        <h2>Customers:</h2>
        <ul>
          {% for cust in game.Customers %}
          <li> 
            {{ cust }}
          </li>
          {% endfor %}
        </ul>
      </div> <!-- text_item -->

    </div> <!-- text_content -->

  </div> <!-- Software_info -->
  
  <div>
    <p>
      {{ game.content }}
    </p>
  </div>

{% endif %}

<hr>

{% endfor %}
</div>

<!-- Volunteer Work -->

<h1> Volunteer Work </h1>

{% for volunteer in site.volunteer %}

<div class="volunteer_block">

  <h2> {{ volunteer.title }} </h2>

  <div id="vol_body">
    <div id="info">
      <div id="info_item">
        <h3> Responsibilities: </h3>
        <ul>
        {% for resp in volunteer.responsibilities %}
          <li>
            {{ resp }}
          </li>
        {% endfor %}
        </ul>    
      </div> <!-- info_item -->

      <div id="info_item">
        <h3> About: </h3>
        {{ volunteer.content }}    
      </div> <!-- info_item -->
    </div> <!-- info -->
    <div id="collage">
    {% for ph in volunteer.photos %}

      <img src= "{{ ph }}">

    {% endfor %}
    </div> <!-- collage -->
  </div> <!-- vol_body -->

  <hr>

</div> <!-- volunteer_block -->

{% endfor %}

<!-- About Container -->

<div id="about_container">

<div>
  <h1>Skills</h1>
  <div class="skills_container">
  
    <div id="skill_list">
      <h2>Engines</h2>
      <div id="engine_list">
        {% for engine in site.data.engines %}
          <img class="skill_logo" src= "{{ engine.image }}">
        {% endfor %}
      </div>
    </div>
    
    <div id="skill_list">
      <h2 id="skill_header">Languages</h2>
      <ul>
        {% for lang in site.data.langs %}
          <li>
          {{ lang.name }}
          </li>
        {% endfor %}
      </ul>
    </div>
    
    <div id="skill_list">
      <h2> Tools </h2>
      <ul>
        {% for tool in site.data.tools %}
          <li>
          {{ tool.name }}
          </li>
        {% endfor %}
      </ul>
    </div>
  </div>
</div>

</div> <!-- about_container --> 

<!-- Socials -->

<hr>

<h1>Contact</h1>

<div class="socials"> 
{% for social in site.data.socials %}
  <a href="{{ social.link }}">
    <img src="{{ social.image }}">
  </a>
{% endfor %}
</div> <!-- Socials -->
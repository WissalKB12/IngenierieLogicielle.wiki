<html>
<body>
<!--StartFragment--><h2 data-start="263" data-end="313" class="">🧾 1er Rendu : Création d’un Cahier des Charges</h2>
<h3 data-start="315" data-end="354" class="">🔗 Lien de la page Wiki (à créer)</h3>
<blockquote data-start="355" data-end="452">
<p data-start="357" data-end="452" class="">Ex : <a data-start="362" data-end="452" rel="noopener" target="_new" class="" href="https://github.com/BhoirSujit/todo-app/wiki">https://github.com/BhoirSujit/todo-app/wiki</a></p>
</blockquote>
<hr data-start="454" data-end="457" class="">
<h3 data-start="459" data-end="521" class="">📝 <strong data-start="466" data-end="521">1. Description détaillée du projet et des objectifs</strong></h3>
<p data-start="523" data-end="586" class=""><strong data-start="523" data-end="540">Nom du projet</strong> : ToDo App – Application de gestion de tâches</p>
<p data-start="588" data-end="926" class=""><strong data-start="588" data-end="610">Objectif principal</strong> :<br data-start="612" data-end="615">
Développer une application web simple permettant à un utilisateur de créer, visualiser, modifier et supprimer des tâches. L’objectif est d’appliquer une architecture <strong data-start="781" data-end="795">Full Stack</strong> (Frontend + Backend + Base de données) et de mettre en œuvre les bonnes pratiques DevOps (versioning, intégration continue, etc.).</p>
<p data-start="928" data-end="961" class=""><strong data-start="928" data-end="961">Fonctionnalités principales :</strong></p>
<ul data-start="962" data-end="1162">
<li data-start="962" data-end="1015" class="">
<p data-start="964" data-end="1015" class="">Ajouter une tâche avec un titre et une description.</p>
</li>
<li data-start="1016" data-end="1052" class="">
<p data-start="1018" data-end="1052" class="">Marquer une tâche comme complétée.</p>
</li>
<li data-start="1053" data-end="1075" class="">
<p data-start="1055" data-end="1075" class="">Supprimer une tâche.</p>
</li>
<li data-start="1076" data-end="1111" class="">
<p data-start="1078" data-end="1111" class="">Interface utilisateur responsive.</p>
</li>
<li data-start="1112" data-end="1162" class="">
<p data-start="1114" data-end="1162" class="">Persistance des données (MongoDB ou autre base).</p>
</li>
</ul>
<hr data-start="1164" data-end="1167" class="">
<h3 data-start="1169" data-end="1222" class="">👥 <strong data-start="1176" data-end="1222">2. Identification des acteurs et des rôles</strong></h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Acteur | Rôle
-- | --
Utilisateur final | Gère ses tâches personnelles (CRUD tâches)
Développeur | Développe le front-end, le back-end, et assure l’intégration complète
Administrateur | Gère la base de données et le déploiement
Scrum Master (si projet en équipe) | Supervise la planification et l’organisation des sprints

</div></div>
<hr data-start="1794" data-end="1797" class="">
<h3 data-start="1799" data-end="1873" class="">✅ <strong data-start="1805" data-end="1873">3. Définition des exigences fonctionnelles et non fonctionnelles</strong></h3>
<h4 data-start="1875" data-end="1909" class="">📌 Exigences fonctionnelles :</h4>
<ul data-start="1910" data-end="2091">
<li data-start="1910" data-end="2091" class="">
<p data-start="1912" data-end="1932" class="">L’utilisateur peut :</p>
<ul data-start="1935" data-end="2091">
<li data-start="1935" data-end="1973" class="">
<p data-start="1937" data-end="1973" class="">Créer une tâche (titre, description)</p>
</li>
<li data-start="1976" data-end="2007" class="">
<p data-start="1978" data-end="2007" class="">Consulter la liste des tâches</p>
</li>
<li data-start="2010" data-end="2030" class="">
<p data-start="2012" data-end="2030" class="">Modifier une tâche</p>
</li>
<li data-start="2033" data-end="2054" class="">
<p data-start="2035" data-end="2054" class="">Supprimer une tâche</p>
</li>
<li data-start="2057" data-end="2091" class="">
<p data-start="2059" data-end="2091" class="">Marquer une tâche comme terminée</p>
</li>
</ul>
</li>
</ul>
<h4 data-start="2093" data-end="2131" class="">⚙️ Exigences non fonctionnelles :</h4>
<ul data-start="2132" data-end="2401">
<li data-start="2132" data-end="2182" class="">
<p data-start="2134" data-end="2182" class="">Application responsive (mobile/tablette/desktop)</p>
</li>
<li data-start="2183" data-end="2214" class="">
<p data-start="2185" data-end="2214" class="">Interface intuitive et fluide</p>
</li>
<li data-start="2215" data-end="2245" class="">
<p data-start="2217" data-end="2245" class="">Temps de réponse &lt; 1 seconde</p>
</li>
<li data-start="2246" data-end="2334" class="">
<p data-start="2248" data-end="2334" class="">Utilisation d’un framework moderne (React pour le front-end, Express pour le back-end)</p>
</li>
<li data-start="2335" data-end="2375" class="">
<p data-start="2337" data-end="2375" class="">Stockage des données en base (MongoDB)</p>
</li>
<li data-start="2376" data-end="2401" class="">
<p data-start="2378" data-end="2401" class="">Code versionné avec Git</p>
</li>
</ul>
<hr data-start="2403" data-end="2406" class="">
<h3 data-start="2408" data-end="2471" class="">🗂️ <strong data-start="2416" data-end="2471">4. Plan de gestion des versions et des branches Git</strong></h3>
<h4 data-start="2473" data-end="2488" class="">Branches :</h4>
<ul data-start="2489" data-end="2800">
<li data-start="2489" data-end="2526" class="">
<p data-start="2491" data-end="2526" class=""><code data-start="2491" data-end="2497">main</code> : version stable et déployée</p>
</li>
<li data-start="2527" data-end="2571" class="">
<p data-start="2529" data-end="2571" class=""><code data-start="2529" data-end="2534">dev</code> : branche de développement principal</p>
</li>
<li data-start="2572" data-end="2657" class="">
<p data-start="2574" data-end="2657" class=""><code data-start="2574" data-end="2585">feature/*</code> : branches pour chaque nouvelle fonctionnalité (ex: <code data-start="2638" data-end="2656">feature/add-task</code>)</p>
</li>
<li data-start="2658" data-end="2692" class="">
<p data-start="2660" data-end="2692" class=""><code data-start="2660" data-end="2670">bugfix/*</code> : corrections de bugs</p>
</li>
<li data-start="2693" data-end="2750" class="">
<p data-start="2695" data-end="2750" class=""><code data-start="2695" data-end="2706">release/*</code> : préparation d’une nouvelle version stable</p>
</li>
<li data-start="2751" data-end="2800" class="">
<p data-start="2753" data-end="2800" class=""><code data-start="2753" data-end="2763">hotfix/*</code> : corrections urgentes en production</p>
</li>
</ul>
<h4 data-start="2802" data-end="2821" class="">Workflow Git :</h4>
<ol data-start="2822" data-end="3038">
<li data-start="2822" data-end="2860" class="">
<p data-start="2825" data-end="2860" class="">Création d’une branche depuis <code data-start="2855" data-end="2860">dev</code></p>
</li>
<li data-start="2861" data-end="2898" class="">
<p data-start="2864" data-end="2898" class="">Développement de la fonctionnalité</p>
</li>
<li data-start="2899" data-end="2944" class="">
<p data-start="2902" data-end="2944" class="">Pull request vers <code data-start="2920" data-end="2925">dev</code> avec revue de code</p>
</li>
<li data-start="2945" data-end="2993" class="">
<p data-start="2948" data-end="2993" class="">Tests automatiques sur l’intégration continue</p>
</li>
<li data-start="2994" data-end="3038" class="">
<p data-start="2997" data-end="3038" class="">Merge vers <code data-start="3008" data-end="3014">main</code> après validation finale</p>
</li>
</ol>
<h4 data-start="3040" data-end="3067" class="">Stratégie de version :</h4>
<ul data-start="3068" data-end="3272">
<li data-start="3068" data-end="3272" class="">
<p data-start="3070" data-end="3154" class="">Suivi des versions via <a data-start="3093" data-end="3130" rel="noopener" target="_new" class="">SemVer</a> : <strong data-start="3133" data-end="3154">MAJOR.MINOR.PATCH</strong></p>
<ul data-start="3157" data-end="3272">
<li data-start="3157" data-end="3192" class="">
<p data-start="3159" data-end="3192" class="">MAJOR : changements incompatibles</p>
</li>
<li data-start="3195" data-end="3239" class="">
<p data-start="3197" data-end="3239" class="">MINOR : ajout de nouvelles fonctionnalités</p>
</li>
<li data-start="3242" data-end="3272" class="">
<p data-start="3244" data-end="3272" class="">PATCH : corrections mineures</p>
</li>
</ul>
</li>
</ul>
<!--EndFragment-->
</body>
</html>




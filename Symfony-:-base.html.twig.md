Dans le répertoire templates de votre projet Symfony, il y a par défaut le fichier base.html.twig.

il s'agit d'u fichier qui est appelé dans toutes vos vues (tous les fichiers du répertoire templates). 

Pour le CSS, exemples de modifications à apporter : 

`  {% block stylesheets %}
		<link href="https://bootswatch.com/5/lux/bootstrap.css" rel="stylesheet">
		{% endblock %}
`

Pour le JS, exemples de modifications à apporter : 

` {% block javascripts %}
		<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script>
        {% endblock %}`

C'est dans ce fichier que devra être présent le code de votre **navbar**. Ainsi , elle sera propagée à l'ensemble de vos pages.
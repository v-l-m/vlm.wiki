Cette page voudrait décrire les conventions en matière de gestion d'erreur de Vlm (qui est encore actuellement un peu incohérente).

* Les contrôles de type et de validité doivent être fait autant que possible en amont (dans site)
  * mais rien n'empêche une fonction interne de faire des sur-vérifications (ce qui générera potentiellement une error importante car non catchée avant)
* Les fonctions retourne TRUE en cas de succès et FALSE en cas d'erreur (ou 1 et 0)
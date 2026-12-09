# Questions fréquentes

**Faut-il une clé, un compte ou une autorisation ?**
Non. Les liens sont publics, gratuits, sans inscription. Seule la liste des applications de retour (`retour=`) est sur demande.

**Le lien ouvre-t-il l'application ou le site ?**
L'application Quran.re si elle est installée et si le système le permet (voir [plateformes](plateformes.md)), sinon le site,
qui est l'application complète. Le lien marche dans les deux cas.

**Puis-je récupérer le texte, les images ou l'audio par ces liens ?**
Non : il n'y a pas d'API. Les liens ouvrent l'application, ils ne renvoient pas de données.

**Pourquoi ne pas mettre de numéro de page ?**
Une page dépend du moushaf (13 ou 15 lignes, éditeur). Le verset, lui, est le même partout. Si vous imposez un moushaf (`m=`),
`page=` est accepté pour ce moushaf seulement.

**Pourquoi ne pas mettre `m=` par défaut ?**
Sans `m=`, chacun voit le passage dans le moushaf auquel il est habitué. Imposez-le seulement si c'est nécessaire (cours
sur une édition précise, page imposée).

**Que se passe-t-il si mon lien contient une erreur ?**
Quran.re ignore la valeur fautive et ouvre le reste ; Tadabbur refuse le lien et le signale. Validez vos valeurs avant d'écrire
le lien (voir [exemples de code](exemples-code.md)).

**Puis-je choisir la langue de l'application ?**
Oui pour Quran.re : `lang=fr|en|es|ar|ur|bn|hi|id`, pour cette ouverture.

**Mes liens d'aujourd'hui fonctionneront-ils dans un an ?**
Oui : les formes publiées sont lues à vie. Revérifiez https://quran.re/dev/links.md pour les nouveautés.

**Comment faire revenir la personne dans mon application ?**
Avec `retour=` si votre application est inscrite sur la liste officielle (voir [construire](construire.md)). Ouvrez une
*issue* pour demander à y figurer.

**Puis-je intégrer Quran.re dans un `<iframe>` ?**
Non, c'est refusé par le site. Ouvrez un lien.

**Comment savoir si l'application est installée ?**
On ne peut pas le savoir, et ce n'est pas nécessaire.

**Un raccourcisseur de lien ou un QR code, ça marche ?**
Oui. Préférez des liens courts pour les QR codes.

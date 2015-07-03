###Lien en relation :

**API de génération d'image** : https://github.com/s992/ng-battlenet

**Documentation angular** : https://docs.angularjs.org/api/ng/directive/select

**Tuto sympa** : http://www.grafikart.fr/formations/angularjs/creer-directive

###json générator
http://beta.json-generator.com/DaVQHxi

Générateur de json a partir d'un template. Exemple :

> [
>   '{{repeat(5, 7)}}',
>   {
>     id : '{{index()}}',
>     name : '{{company()}}',
>     content : '{{lorem(6)}}',
>     comments : [
>     '{{repeat(1, 3)}}',
>     {
>       username: '{{firstName()}}',
>       city: '{{city()}}',
>       email: function (tags) {
>         // Email tag is deprecated, because now you can produce an email as simple as this:
>         return (this.username + '@' + this.city + '.com').toLowerCase();
>       },
>       content: '{{lorem(1, "words")}}'
>     }
>   ]
>   }
> ]

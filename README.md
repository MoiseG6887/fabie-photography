# Fabie Photography

Site vitrine de Fabie Photography (Trois-Rivières) : services et tarifs, galerie, équipe, horaires et formulaire de demande de réservation (sans paiement).

- `index.html` : tout le site (une seule page).
- `netlify.toml` : réglages d'hébergement Netlify et en-têtes de sécurité.

Les demandes de réservation sont envoyées à photographyfabie@gmail.com via FormSubmit. À la première demande, confirmer l'adresse avec le lien reçu par courriel.

Important : la balise Content-Security-Policy de `index.html` contient l'empreinte (sha256) du script de la page. Toute modification du script exige de recalculer cette empreinte, sinon le formulaire et l'affichage dynamique cessent de fonctionner.


<html lang="fr">

<head>

<meta charset="UTF-8">

<title>Indice Secret – Bunker</title>

<style>

body {

    font-family: 'Georgia', serif; /* Police type “lettre” */

    background-color: #f3e4d0; /* Fond beige clair / marron clair */

    color: #3e2f1c; /* Couleur texte foncée */

    padding: 40px;

}

#secret {

    display: none;

    font-style: italic; /* Texte en italique pour effet lettre */

    line-height: 1.8;

    max-width: 600px;

    margin: auto;

    border: 1px solid #cbb79b;

    padding: 20px;

    background-color: #fff3e0; /* Fond légèrement plus clair pour la lettre */

}

#login {

    text-align: center;

    max-width: 400px;

    margin: auto;

}

input {

    padding: 10px;

    font-size: 16px;

    margin-top: 10px;

}

button {

    padding: 10px 15px;

    font-size: 16px;

    margin-top: 10px;

    cursor: pointer;

}

</style>

<script>

function checkPassword() {

    var pass = document.getElementById("password").value;

    if(pass === "LAPERLENOIRE") { // Remplace MONCODE par ton mot de passe

        document.getElementById("secret").style.display = "block";

        document.getElementById("login").style.display = "none";

    } else {

        alert("Mot de passe incorrect !");

    }

}

</script>

</head>

<body>



<div id="login">

<h2>Entrez le code pour accéder à l'indice</h2>

<input type="password" id="password" placeholder="Votre code">

<br>

<button onclick="checkPassword()">Valider</button>

</div>



<div id="secret">

<h2>Bravo, vous avez retrouvé la perle !</h2>

<p>Après tant d’années, le miracle est enfin arrivé. Le sort qui pesait sur cet amour ancien peut désormais se dissiper, et la lumière renaître dans ce lien qui semblait perdu à jamais.
Mais le chemin n’est pas encore terminé. Il vous appartient de rendre la perle à l’océan, de lui restituer sa liberté et de refermer le cycle commencé des décennies plus tôt.
Un dernier message vous attendra, mais il ne s’ouvrira qu’une fois votre devoir accompli.
</p>

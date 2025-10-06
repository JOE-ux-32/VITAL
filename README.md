<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portfolio - Vital Plajoe | Assistant Comptable</title>
    <meta name="description" content="Portfolio de Vital Plajoe, étudiant en BTS Comptabilité et Gestion, alternance assistant comptable, septembre 2025.">
    <meta property="og:title" content="Portfolio - Vital Plajoe, Assistant Comptable">
    <meta property="og:description" content="Étudiant rigoureux en Comptabilité et Gestion, alternance septembre 2025.">
    <meta property="og:image" content="[VOTRE_LIEN_VERS_LA_PHOTO]">
    <meta property="og:url" content="[VOTRE_URL_DU_SITE]">
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
    <style>
        :root { --color-primary: #1e3a8a; --color-accent: #08efb9; }
        body { font-family: 'Inter', sans-serif; scroll-behavior: smooth; }
        .card-hover { transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .card-hover:hover { transform: translateY(-5px); box-shadow: 0 15px 25px -5px rgba(0,0,0,0.1), 0 5px 10px -5px rgba(0,0,0,0.04); }
        .fade-in { animation: fadeIn 1s ease-in-out; }
        @keyframes fadeIn { 0% { opacity: 0; transform: translateY(20px); } 100% { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body class="bg-gray-50 text-gray-800">
    <header class="bg-white shadow-lg fixed w-full z-20">
        <nav class="max-w-7xl mx-auto px-6 py-5 flex justify-between items-center">
            <h1 class="text-2xl font-extrabold text-[var(--color-primary)]">Vital Plajoe</h1>
            <ul class="hidden md:flex space-x-8">
                <li><a href="#accueil" class="hover:text-[var(--color-accent)] font-semibold transition">Accueil</a></li>
                <li><a href="#a-propos" class="hover:text-[var(--color-accent)] font-semibold transition">À propos</a></li>
                <li><a href="#competences" class="hover:text-[var(--color-accent)] font-semibold transition">Compétences</a></li>
                <li><a href="#experiences" class="hover:text-[var(--color-accent)] font-semibold transition">Expériences</a></li>
                <li><a href="#formation" class="hover:text-[var(--color-accent)] font-semibold transition">Formation</a></li>
                <li><a href="#interets" class="hover:text-[var(--color-accent)] font-semibold transition">Intérêts</a></li>
                <li><a href="#contact" class="hover:text-[var(--color-accent)] font-semibold transition">Contact</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section id="accueil" class="min-h-screen flex items-center pt-24 pb-12 bg-[var(--color-primary)] text-white fade-in">
            <div class="max-w-7xl mx-auto px-6 text-center">
                <h2 class="text-4xl md:text-7xl font-extrabold mb-6">Vital PLAJOE</h2>
                <p class="text-xl md:text-3xl font-light mb-10 max-w-5xl mx-auto">
                    Étudiant en Comptabilité et Gestion, alternance <span class="font-bold text-[var(--color-accent)]">Assistant Comptable</span> septembre 2025.
                </p>
                <a href="#contact" class="bg-[var(--color-accent)] text-gray-900 px-10 py-4 rounded-full text-xl font-bold hover:bg-amber-400 transition card-hover">Me Contacter</a>
            </div>
        </section>

        <section id="a-propos" class="py-24 bg-white fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1 text-[var(--color-primary)]">À Propos</h2>
                <p class="text-xl text-gray-700 max-w-4xl mx-auto text-center leading-relaxed">
                    Vital Plajoe, étudiant en BTS Comptabilité et Gestion à ESG-Finance Paris. Âgé de 22 ans, je recherche une alternance assistant comptable pour septembre 2025. Rigoureux, organisé, avec un esprit analytique.
                </p>
            </div>
        </section>

        <section id="competences" class="py-24 bg-gray-50 fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1 text-[var(--color-primary)]">Compétences</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
                    <article class="bg-white p-8 rounded-xl shadow-lg card-hover border-t-4 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-bold mb-4 text-[var(--color-primary)]">Comptabilité & Finance</h3>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Saisie, comptabilisation (factures, banques, OD)</li>
                            <li>Gestion de paie, lettrage, pointage</li>
                            <li>Rapprochement bancaire, TVA</li>
                        </ul>
                    </article>
                    <article class="bg-white p-8 rounded-xl shadow-lg card-hover border-t-4 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-bold mb-4 text-[var(--color-primary)]">Outils & Logiciels</h3>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Microsoft Office (Excel, Word, PowerPoint)</li>
                            <li>Logiciels comptables : Cegid, Full</li>
                        </ul>
                    </article>
                    <article class="bg-white p-8 rounded-xl shadow-lg card-hover border-t-4 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-bold mb-4 text-[var(--color-primary)]">Atouts & Langues</h3>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Rigueur, organisation, adaptabilité</li>
                            <li>Gestion du temps et priorités</li>
                            <li>Anglais : B1 (Intermédiaire)</li>
                        </ul>
                    </article>
                </div>
            </div>
        </section>

        <section id="experiences" class="py-24 bg-white fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1 text-[var(--color-primary)]">Expériences</h2>
                <div class="space-y-12 max-w-5xl mx-auto">
                    <article class="p-8 rounded-xl shadow-xl border-l-4 bg-gray-100 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-extrabold mb-1 text-[var(--color-primary)]">Assistant comptable - S.P.L EXPERTISE</h3>
                        <p class="text-gray-600 italic mb-3">Juin 2025 - Juillet 2025 | Évry-Courcouronnes (Stage)</p>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Saisie et comptabilisation factures</li>
                            <li>Rapprochement bancaire, lettrage</li>
                            <li>Comptabilisation TVA, OD</li>
                        </ul>
                    </article>
                    <article class="p-8 rounded-xl shadow-xl border-l-4 bg-gray-100 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-extrabold mb-1 text-[var(--color-primary)]">Stagiaire comptable - Cabinet ACEF</h3>
                        <p class="text-gray-600 italic mb-3">Juin 2023 - Juin 2024 | Lomé, Togo</p>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Gestion paie, traitement factures</li>
                            <li>Création comptes clients/fournisseurs</li>
                            <li>Relances, gestion litiges</li>
                        </ul>
                    </article>
                    <article class="p-8 rounded-xl shadow-xl border-l-4 bg-gray-100 border-[var(--color-accent)]">
                        <h3 class="text-2xl font-extrabold mb-1 text-[var(--color-primary)]">Caissier - Oriental Fast-Food</h3>
                        <p class="text-gray-600 italic mb-3">Janvier 2022 - Mars 2023 | Lomé, Togo</p>
                        <ul class="list-disc list-inside space-y-1 text-gray-700 ml-4">
                            <li>Gestion transactions espèces/carte</li>
                            <li>Accueil, assistance clients</li>
                        </ul>
                    </article>
                </div>
            </div>
        </section>

        <section id="formation" class="py-24 bg-gray-50 fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1 text-[var(--color-primary)]">Formation</h2>
                <div class="space-y-10 max-w-4xl mx-auto">
                    <article class="bg-white p-8 rounded-xl shadow-lg card-hover border-l-8 border-[var(--color-primary)]">
                        <h3 class="text-2xl font-bold text-gray-900">BTS Comptabilité et Gestion (en cours)</h3>
                        <p class="text-gray-700 font-medium mt-1 mb-1">Depuis 2024</p>
                        <p class="text-gray-600">ESG-Finance, Paris</p>
                    </article>
                    <article class="bg-white p-8 rounded-xl shadow-lg card-hover border-l-8 border-[var(--color-primary)]">
                        <h3 class="text-2xl font-bold text-gray-900">Baccalauréat Techniques Quantitatives</h3>
                        <p class="text-gray-700 font-medium mt-1 mb-1">2022 - 2023</p>
                        <p class="text-gray-600">Institut KOUVAHEY, Lomé, Togo</p>
                    </article>
                </div>
            </div>
        </section>

        <section id="interets" class="py-24 bg-white fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1 text-[var(--color-primary)]">Intérêts</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
                    <article class="bg-gray-50 p-8 rounded-xl shadow-lg text-center card-hover">
                        <h3 class="text-2xl font-bold mb-3 text-[var(--color-primary)]">⚽ Football</h3>
                        <p class="text-gray-700">Esprit d'équipe, discipline.</p>
                    </article>
                    <article class="bg-gray-50 p-8 rounded-xl shadow-lg text-center card-hover">
                        <h3 class="text-2xl font-bold mb-3 text-[var(--color-primary)]">✈️ Voyages</h3>
                        <p class="text-gray-700">Découverte cultures, adaptabilité.</p>
                    </article>
                    <article class="bg-gray-50 p-8 rounded-xl shadow-lg text-center card-hover">
                        <h3 class="text-2xl font-bold mb-3 text-[var(--color-primary)]">🤝 Bénévolat</h3>
                        <p class="text-gray-700">Engagement social, responsabilité.</p>
                    </article>
                </div>
            </div>
        </section>

        <section id="contact" class="py-24 bg-[var(--color-primary)] text-white fade-in">
            <div class="max-w-7xl mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-16 border-b-4 border-[var(--color-accent)] pb-1">Contact</h2>
                <div class="max-w-lg mx-auto bg-gray-800 p-10 rounded-xl shadow-2xl">
                    <div class="text-center mb-8 space-y-3">
                        <p class="text-xl"><strong class="text-[var(--color-accent)]">Email :</strong> <a href="mailto:plajoevital@gmail.com" class="hover:text-amber-400 transition underline">plajoevital@gmail.com</a></p>
                        <p class="text-xl"><strong class="text-[var(--color-accent)]">Téléphone :</strong> <a href="tel:+33745042320" class="hover:text-amber-400 transition underline">+33 7 45 04 23 20</a></p>
                        <p class="text-xl"><strong class="text-[var(--color-accent)]">LinkedIn :</strong> <a href="https://www.linkedin.com/in/vital-plajoe-40b0b4350" class="hover:text-amber-400 transition underline">Profil LinkedIn</a></p>
                        <p class="text-md text-gray-400">20 av. Léon Blum, Épinay-sur-Seine 93800</p>
                    </div>
                    <form action="[VOTRE_ENDPOINT_FORMSPREE]" method="POST" class="space-y-4">
                        <input type="text" name="name" placeholder="Nom" required class="w-full p-4 border border-gray-600 rounded-lg bg-gray-700 text-white focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)]">
                        <input type="email" name="_replyto" placeholder="Email" required class="w-full p-4 border border-gray-600 rounded-lg bg-gray-700 text-white focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)]">
                        <textarea name="message" placeholder="Message" rows="6" required class="w-full p-4 border border-gray-600 rounded-lg bg-gray-700 text-white focus:outline-none focus:ring-2 focus:ring-[var(--color-accent)]"></textarea>
                        <button type="submit" class="w-full bg-[var(--color-accent)] text-gray-900 p-4 rounded-lg font-bold text-lg hover:bg-amber-400 transition card-hover">Envoyer</button>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-8 text-center">
        <p class="max-w-7xl mx-auto px-6">© 2025 Vital Plajoe. Tous droits réservés.</p>
    </footer>
</body>
</html>

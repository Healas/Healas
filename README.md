
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Espace Pédagogique - Enseignant</title>
    <meta name="description" content="Espace pédagogique d'Abdoul Nasser Ibrahim : cours, ressources, devoirs et contact pour les élèves et parents." />
    <!-- Open Graph (basique) -->
    <meta property="og:title" content="Espace Pédagogique - Abdoul Nasser Ibrahim" />
    <meta property="og:description" content="Cours, ressources et devoirs pour le collège et le lycée." />
    <meta property="og:type" content="website" />
    <!-- Préconnect pour Google Fonts -->
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
    <!-- Chargement de Tailwind CSS (CDN pour prototype) -->
    <script src="https://cdn.tailwindcss.com"></script>

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f9fb;
        }
        /* Style personnalisé pour les boutons CTA */
        .cta-button {
            transition: all 0.3s ease;
        }
        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(59, 130, 246, 0.4);
        }
    </style>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'primary-blue': '#3b82f6', /* Blue 500 */
                        'secondary-gray': '#e5e7eb', /* Gray 200 */
                        'text-dark': '#1f2937',
                    },
                }
            }
        }
    </script>
</head>
<body class="text-text-dark">

    <!-- En-tête et Navigation -->
    <header class="bg-white shadow-md sticky top-0 z-50" role="banner">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- Logo/Titre du Site -->
                <a href="#accueil" class="text-xl font-bold text-primary-blue hover:text-blue-700 transition duration-300" aria-label="Aller à l'accueil">
                    Espace Pédagogique
                </a>

                <!-- Navigation Desktop -->
                <nav class="hidden md:flex space-x-8" role="navigation" aria-label="Menu principal">
                    <a href="#accueil" class="text-gray-600 hover:text-primary-blue transition duration-300 font-medium">Accueil</a>
                    <a href="#cours" class="text-gray-600 hover:text-primary-blue transition duration-300 font-medium">Cours & Ressources</a>
                    <a href="#apropos" class="text-gray-600 hover:text-primary-blue transition duration-300 font-medium">À Propos</a>
                    <a href="#devoirs" class="text-gray-600 hover:text-primary-blue transition duration-300 font-medium">Devoirs</a>
                    <a href="#contact" class="text-white bg-primary-blue py-1.5 px-4 rounded-lg shadow-lg hover:bg-blue-700 transition duration-300 cta-button">Contact</a>
                </nav>

                <!-- Bouton Menu Mobile -->
                <button id="mobile-menu-button" class="md:hidden p-2 rounded-lg text-gray-600 hover:bg-secondary-gray transition duration-300" aria-label="Menu" aria-controls="mobile-menu" aria-expanded="false">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7"></path></svg>
                </button>
            </div>
        </div>

        <!-- Menu Mobile (caché par défaut) -->
        <div id="mobile-menu" class="hidden bg-white border-t border-secondary-gray md:hidden" role="navigation" aria-label="Menu mobile">
            <nav class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#accueil" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-secondary-gray transition duration-300">Accueil</a>
                <a href="#cours" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-secondary-gray transition duration-300">Cours & Ressources</a>
                <a href="#apropos" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-secondary-gray transition duration-300">À Propos</a>
                <a href="#devoirs" class="block px-3 py-2 rounded-md text-base font-medium text-gray-700 hover:bg-secondary-gray transition duration-300">Devoirs</a>
                <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-white bg-primary-blue hover:bg-blue-700 transition duration-300">Contact</a>
            </nav>
        </div>
    </header>

    <main>
        <!-- Section Accueil/Héros -->
        <section id="accueil" class="pt-16 pb-24 bg-primary-blue text-white rounded-b-3xl shadow-xl" role="region" aria-label="Accueil">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between">
                <div class="md:w-1/2 mb-10 md:mb-0 text-center md:text-left">
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold leading-tight mb-4">
                        Bienvenue sur mon Espace Pédagogique
                    </h1>
                    <p class="text-lg sm:text-xl font-light mb-8">
                        Je suis <strong>Abdoul Nasser Ibrahim</strong>, votre enseignant. Découvrez les cours, les ressources et les outils pour réussir votre année.
                    </p>
                    <a href="#cours" class="cta-button inline-flex items-center justify-center px-8 py-3 border border-transparent text-base font-medium rounded-full shadow-lg text-primary-blue bg-white hover:bg-gray-100 transition duration-300">
                        Explorer les Cours
                    </a>
                </div>
                <!-- Image/Placeholder de l'Enseignant -->
                <div class="md:w-1/3">
                    <div class="w-48 h-48 sm:w-64 sm:h-64 mx-auto bg-gray-300 rounded-full flex items-center justify-center shadow-2xl border-4 border-white overflow-hidden" role="img" aria-label="Photo de Abdoul Nasser Ibrahim (placeholder)">
                        <!-- Remplacez le SVG par une image réelle : <img src='URL' alt='Photo de Abdoul Nasser Ibrahim' class='w-full h-full object-cover'/> -->
                        <svg class="w-2/3 h-2/3 text-primary-blue opacity-50" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"></path></svg>
                    </div>
                    <p class="text-center mt-3 text-sm italic opacity-80">
                        <strong>Abdoul Nasser Ibrahim</strong>, Professeur
                    </p>
                </div>
            </div>
        </section>

        <!-- Section Cours & Ressources -->
        <section id="cours" class="py-20" role="region" aria-label="Cours et ressources">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-center mb-12 text-text-dark">
                    Cours & Ressources Pédagogiques
                </h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <!-- Carte 1: Mathématiques -->
                    <div class="bg-white p-6 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 border border-secondary-gray flex flex-col">
                        <div class="text-3xl text-red-500 mb-4">
                            <!-- Icône Mathématiques (Calculatrice SVG) -->
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 7h6m0 10v-3m-6 3h6m0 0l-4-4m4 4l-4-4"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14 10h-4v4h4v-4z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m-4-8H4m16 0h-4"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold mb-3 text-text-dark">Mathématiques (Lycée)</h3>
                        <p class="text-gray-600 flex-grow">
                            Toutes les fiches de révision, exercices corrigés et sujets d'examen pour les classes de Seconde, Première et Terminale. Accès aux chapitres d'Analyse et de Géométrie.
                        </p>
                        <button class="mt-4 w-full bg-primary-blue text-white py-2 rounded-lg hover:bg-blue-700 transition duration-300 cta-button text-sm font-semibold">
                            Voir les Fiches (PDF)
                        </button>
                    </div>

                    <!-- Carte 2: Physique-Chimie -->
                    <div class="bg-white p-6 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 border border-secondary-gray flex flex-col">
                        <div class="text-3xl text-green-500 mb-4">
                            <!-- Icône Physique (Atome SVG) -->
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold mb-3 text-text-dark">Physique-Chimie (Collège)</h3>
                        <p class="text-gray-600 flex-grow">
                            Expériences, protocoles de laboratoire et synthèses de cours pour les niveaux 4ème et 3ème. Focus sur l'électricité, la mécanique et la chimie.
                        </p>
                        <button class="mt-4 w-full bg-primary-blue text-white py-2 rounded-lg hover:bg-blue-700 transition duration-300 cta-button text-sm font-semibold">
                            Accéder aux Expériences
                        </button>
                    </div>

                    <!-- Carte 3: Informatique -->
                    <div class="bg-white p-6 rounded-xl shadow-lg hover:shadow-2xl transition duration-300 border border-secondary-gray flex flex-col">
                        <div class="text-3xl text-yellow-500 mb-4">
                            <!-- Icône Informatique (Code SVG) -->
                            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4m-12 0l-4-4 4-4"></path></svg>
                        </div>
                        <h3 class="text-xl font-bold mb-3 text-text-dark">Initiation à la Programmation</h3>
                        <p class="text-gray-600 flex-grow">
                            Ressources pour le langage Python : tutoriels pour débutants, projets simples (Scratch pour le collège) et défis de codage pour les plus avancés.
                        </p>
                        <button class="mt-4 w-full bg-primary-blue text-white py-2 rounded-lg hover:bg-blue-700 transition duration-300 cta-button text-sm font-semibold">
                            Tutoriels Python
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- Section Devoirs (Nouveau) -->
        <section id="devoirs" class="py-20 bg-secondary-gray" role="region" aria-label="Devoirs et annonces">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-center mb-12 text-text-dark">
                    Liste des Devoirs & Annonces
                </h2>
                <div class="max-w-3xl mx-auto bg-white p-6 rounded-xl shadow-lg border border-secondary-gray">
                    <p class="text-gray-600 italic mb-4">Cette section sera gérée par une base de données en temps réel pour une mise à jour facile.</p>

                    <!-- Liste statique temporaire -->
                    <ul class="space-y-4">
                        <li class="p-3 border-b border-gray-100 flex justify-between items-center">
                            <div>
                                <h4 class="font-bold text-lg">Maths: Chapitre 3 - Exercices 12, 14 (Seconde)</h4>
                                <p class="text-sm text-gray-500">Thème: Fonctions affines. À rendre pour le 15 novembre.</p>
                            </div>
                            <span class="text-sm bg-red-100 text-red-700 px-3 py-1 rounded-full">Urgent</span>
                        </li>
                        <li class="p-3 border-b border-gray-100 flex justify-between items-center">
                            <div>
                                <h4 class="font-bold text-lg">Physique: Rapport de Labo (3ème)</h4>
                                <p class="text-sm text-gray-500">Sujet: Mesure de la résistance électrique. À rendre pour le 22 novembre.</p>
                            </div>
                            <span class="text-sm bg-green-100 text-green-700 px-3 py-1 rounded-full">À Venir</span>
                        </li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Section À Propos/Philosophie -->
        <section id="apropos" class="py-20 bg-white border-t border-b border-secondary-gray" role="region" aria-label="À propos">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <h2 class="text-3xl sm:text-4xl font-extrabold text-center mb-12 text-text-dark">
                    Ma Philosophie d'Enseignement
                </h2>
                <div class="max-w-4xl mx-auto bg-secondary-gray p-8 rounded-xl shadow-inner">
                    <p class="text-lg text-gray-700 mb-4 leading-relaxed">
                        L'éducation ne se limite pas à la transmission de connaissances ; c'est avant tout l'art d'éveiller la curiosité et de développer l'autonomie chez l'élève. Mon approche est résolument centrée sur l'engagement actif. J'utilise des outils numériques interactifs pour proposer des défis concrets et des projets qui donnent du sens aux concepts abstraits, notamment en mathématiques et en sciences.
                    </p>
                    <ul class="list-none space-y-3 mt-6 text-gray-800">
                        <li class="flex items-start">
                            <span class="text-primary-blue font-bold mr-3">✓</span> Apprentissage par Projets (ABP).
                        </li>
                        <li class="flex items-start">
                            <span class="text-primary-blue font-bold mr-3">✓</span> Utilisation de ressources en ligne pour l'auto-évaluation.
                        </li>
                        <li class="flex items-start">
                            <span class="text-primary-blue font-bold mr-3">✓</span> Disponibilité pour le soutien et les questions des élèves.
                        </li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Section Contact Rapide -->
        <section id="contact" class="py-20" role="region" aria-label="Contact">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h2 class="text-3xl sm:text-4xl font-extrabold mb-4 text-text-dark">
                    Me Contacter
                </h2>
                <p class="text-lg text-gray-600 mb-8 max-w-2xl mx-auto">
                    Que vous soyez élève, parent ou collègue, n'hésitez pas à me contacter pour toute question concernant les cours, les devoirs ou le suivi scolaire.
                </p>

                <div class="flex flex-col sm:flex-row justify-center space-y-4 sm:space-y-0 sm:space-x-6">
                    <div class="bg-white p-6 rounded-xl shadow-lg border border-secondary-gray flex flex-col items-center hover:shadow-xl transition duration-300">
                        <span class="text-primary-blue text-2xl mb-2 font-bold">Email Pédagogique</span>
                        <p class="text-gray-700"><strong>abdoul.ibrahim@ecole.fr</strong></p>
                        <a href="mailto:abdoul.ibrahim@ecole.fr" class="mt-3 text-sm font-medium text-primary-blue hover:text-blue-700">Envoyer un Email</a>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg border border-secondary-gray flex flex-col items-center hover:shadow-xl transition duration-300">
                        <span class="text-primary-blue text-2xl mb-2 font-bold">Rendez-vous Téléphonique</span>
                        <p class="text-gray-700"><strong>+33 6 12 34 56 78</strong></p>
                        <p class="mt-3 text-xs text-gray-500">Du Lundi au Vendredi (16h - 18h)</p>
                    </div>
                </div>

                <!-- Section Réseaux Sociaux -->
                <div class="mt-12">
                    <h3 class="text-xl font-bold mb-4 text-text-dark">Suivez-moi</h3>
                    <div class="flex justify-center space-x-6">
                        <!-- Placeholder pour YouTube -->
                        <a href="#" class="text-gray-500 hover:text-red-600 transition duration-300" aria-label="YouTube">
                            <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M19.615 3.195a2.636 2.636 0 00-1.874-1.873C16.92 1 12 1 12 1s-4.92 0-5.741.322a2.636 2.636 0 00-1.874 1.873A25.043 25.043 0 002 12a25.043 25.043 0 00.385 8.805c.34.626.885 1.17 1.511 1.511a2.636 2.636 0 001.873.385C7.08 23 12 23 12 23s4.92 0 5.741-.322a2.636 2.636 0 001.874-1.873A25.043 25.043 0 0022 12a25.043 25.043 0 00-.385-8.805zM9.545 15.5l5.955-3.5-5.955-3.5v7z"></path></svg>
                        </a>
                        <!-- Placeholder pour Twitter/X -->
                        <a href="#" class="text-gray-500 hover:text-blue-500 transition duration-300" aria-label="Twitter/X">
                            <svg class="w-8 h-8" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path d="M18.901 1.05h3.693L15.353 10.9L24 23H17.433l-5.617-7.05L5 23H1l8.526-11.442L1.05 1H8.16L13.56 8.351L18.901 1.05zM15.42 20.841h2.155L6.095 3.01H3.77z"></path></svg>
                        </a>
                    </div>
                </div>

            </div>
        </section>
    </main>

    <!-- Pied de Page -->
    <footer class="bg-text-dark py-8 mt-12" role="contentinfo">
        <div class="container mx-auto px-4 sm:px-6 lg:px-8 text-center text-gray-400">
            <p>&copy; 2024 Espace Pédagogique | <strong>Abdoul Nasser Ibrahim</strong>. Tous droits réservés.</p>
            <p class="mt-2 text-sm">Conçu pour l'éducation et l'accessibilité.</p>
        </div>
    </footer>

    <!-- Script pour la navigation mobile -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            const menuLinks = mobileMenu.querySelectorAll('a');

            // Toggle menu on button click with aria-expanded
            mobileMenuButton.addEventListener('click', () => {
                const expanded = mobileMenuButton.getAttribute('aria-expanded') === 'true';
                mobileMenuButton.setAttribute('aria-expanded', String(!expanded));
                mobileMenu.classList.toggle('hidden');
            });

            // Close menu when a link is clicked (for single-page navigation)
            menuLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                    mobileMenuButton.setAttribute('aria-expanded', 'false');
                });
            });

            // Smooth scrolling for navigation links (safety check if target exists)
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    // Allow normal behavior for empty/placeholder links
                    const href = this.getAttribute('href');
                    if (!href || href === '#') return;

                    const target = document.querySelector(href);
                    if (!target) return;

                    e.preventDefault();
                    target.scrollIntoView({
                        behavior: 'smooth'
                    });
                });
            });
        });
    </script>
</body>
</html>
 <!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lina Farhan - IT Engineer & Web Developer</title>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-green: #2ecc71;
            --light-green: #d5f4e6;
            --dark-green: #27ae60;
            --text-dark: #2c3e50;
            --text-light: #7f8c8d;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            color: var(--text-dark);
        }
        
        .arabic-text {
            font-family: 'Cairo', sans-serif;
            direction: rtl;
        }
        
        .hero-bg {
            background: linear-gradient(135deg, #e8f5e9 0%, #c8e6c9 100%);
        }
        
        .skill-bar {
            height: 8px;
            border-radius: 4px;
            background-color: #e0e0e0;
            overflow: hidden;
        }
        
        .skill-progress {
            height: 100%;
            border-radius: 4px;
            background-color: var(--primary-green);
            transition: width 1s ease-in-out;
        }
        
        .timeline-item {
            position: relative;
            padding-left: 30px;
            margin-bottom: 30px;
        }
        
        .timeline-item:before {
            content: '';
            position: absolute;
            left: 0;
            top: 5px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: var(--primary-green);
        }
        
        .timeline-item:after {
            content: '';
            position: absolute;
            left: 5px;
            top: 17px;
            width: 2px;
            height: calc(100% + 13px);
            background-color: #e0e0e0;
        }
        
        .timeline-item:last-child:after {
            display: none;
        }
        
        .project-card {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .project-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        
        .language-switch {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            background: white;
            border-radius: 20px;
            padding: 5px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body class="bg-gray-50">
    <div id="app">
        <!-- Language Toggle -->
        <div class="language-switch">
            <button 
                @click="currentLanguage = 'en'" 
                :class="currentLanguage === 'en' ? 'bg-green-500 text-white' : 'bg-gray-200 text-gray-700'"
                class="px-3 py-1 rounded-full text-sm font-medium transition-colors"
            >
                EN
            </button>
            <button 
                @click="currentLanguage = 'ar'" 
                :class="currentLanguage === 'ar' ? 'bg-green-500 text-white' : 'bg-gray-200 text-gray-700'"
                class="px-3 py-1 rounded-full text-sm font-medium transition-colors"
            >
                AR
            </button>
        </div>

        <!-- Navigation -->
        <nav class="bg-white shadow-md sticky top-0 z-50">
            <div class="container mx-auto px-4 py-3 flex justify-between items-center">
                <a href="#" class="text-xl font-bold text-green-600">{{ content[currentLanguage].nav.brand }}</a>
                <div class="hidden md:flex space-x-8">
                    <a v-for="(item, index) in content[currentLanguage].nav.links" 
                       :key="index" 
                       :href="item.href" 
                       class="text-gray-700 hover:text-green-600 transition-colors"
                    >
                        {{ item.text }}
                    </a>
                </div>
                <button class="md:hidden text-gray-700">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </nav>

        <!-- Hero Section -->
        <section class="hero-bg py-20 md:py-32">
            <div class="container mx-auto px-4 text-center">
                <h1 class="text-4xl md:text-6xl font-bold mb-4" :class="currentLanguage === 'ar' ? 'arabic-text' : ''">
                    {{ content[currentLanguage].hero.name }}
                </h1>
                <p class="text-xl md:text-2xl text-gray-700 mb-8 max-w-2xl mx-auto">
                    {{ content[currentLanguage].hero.title }}
                </p>
                <p class="text-lg text-gray-600 mb-10 max-w-2xl mx-auto" :class="currentLanguage === 'ar' ? 'arabic-text' : ''">
                    {{ content[currentLanguage].hero.description }}
                </p>
                <div class="flex justify-center space-x-4">
                    <a href="#projects" class="bg-green-500 hover:bg-green-600 text-white px-6 py-3 rounded-lg font-medium transition-colors">
                        {{ content[currentLanguage].hero.cta }}
                    </a>
                    <a href="#contact" class="border border-green-500 text-green-500 hover:bg-green-50 px-6 py-3 rounded-lg font-medium transition-colors">
                        {{ content[currentLanguage].hero.contact }}
                    </a>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].about.title }}</h2>
                <div class="flex flex-col md:flex-row gap-8">
                    <div class="md:w-1/2">
                        <p class="text-gray-700 mb-6 leading-relaxed" :class="currentLanguage === 'ar' ? 'arabic-text' : ''">
                            {{ content[currentLanguage].about.bio }}
                        </p>
                        <div class="bg-green-50 p-6 rounded-lg">
                            <h3 class="text-xl font-semibold mb-4">{{ content[currentLanguage].about.education.title }}</h3>
                            <ul class="space-y-4">
                                <li v-for="(edu, index) in content[currentLanguage].about.education.items" :key="index" class="flex items-start">
                                    <i class="fas fa-graduation-cap text-green-500 mt-1 mr-3"></i>
                                    <div>
                                        <h4 class="font-medium">{{ edu.degree }}</h4>
                                        <p class="text-gray-600 text-sm">{{ edu.institution }} ({{ edu.year }})</p>
                                    </div>
                                </li>
                            </ul>
                        </div>
                    </div>
                    <div class="md:w-1/2">
                        <div class="bg-gray-100 h-64 rounded-lg flex items-center justify-center">
                            <i class="fas fa-user text-gray-400 text-6xl"></i>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].skills.title }}</h2>
                
                <div class="mb-12">
                    <h3 class="text-xl font-semibold mb-6">{{ content[currentLanguage].skills.technical.title }}</h3>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <div v-for="(skill, index) in content[currentLanguage].skills.technical.items" :key="index" class="bg-white p-4 rounded-lg shadow-sm">
                            <div class="flex justify-between mb-2">
                                <span class="font-medium">{{ skill.name }}</span>
                                <span class="text-green-600">{{ skill.level }}%</span>
                            </div>
                            <div class="skill-bar">
                                <div class="skill-progress" :style="{ width: skill.level + '%' }"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-xl font-semibold mb-6">{{ content[currentLanguage].skills.soft.title }}</h3>
                    <div class="flex flex-wrap gap-3">
                        <span v-for="(skill, index) in content[currentLanguage].skills.soft.items" :key="index" 
                              class="bg-green-100 text-green-800 px-4 py-2 rounded-full">
                            {{ skill }}
                        </span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Experience Section -->
        <section id="experience" class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].experience.title }}</h2>
                
                <div class="max-w-3xl mx-auto">
                    <div v-for="(job, index) in content[currentLanguage].experience.items" :key="index" class="timeline-item">
                        <h3 class="text-xl font-semibold">{{ job.position }}</h3>
                        <p class="text-green-600 font-medium">{{ job.company }} | {{ job.period }}</p>
                        <p class="text-gray-700 mt-2" :class="currentLanguage === 'ar' ? 'arabic-text' : ''">{{ job.description }}</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Education Timeline -->
        <section id="education" class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].education.title }}</h2>
                
                <div class="max-w-3xl mx-auto">
                    <div v-for="(edu, index) in content[currentLanguage].education.items" :key="index" class="timeline-item">
                        <h3 class="text-xl font-semibold">{{ edu.degree }}</h3>
                        <p class="text-green-600 font-medium">{{ edu.institution }} | {{ edu.year }}</p>
                        <p class="text-gray-700 mt-2">{{ edu.details }}</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Certifications -->
        <section id="certifications" class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].certifications.title }}</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <div v-for="(cert, index) in content[currentLanguage].certifications.items" :key="index" 
                         class="bg-green-50 p-6 rounded-lg border border-green-100">
                        <i class="fas fa-certificate text-green-500 text-2xl mb-4"></i>
                        <h3 class="text-lg font-semibold mb-2">{{ cert.name }}</h3>
                        <p class="text-gray-600">{{ cert.issuer }} ({{ cert.year }})</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects -->
        <section id="projects" class="py-16 bg-gray-50">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].projects.title }}</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div v-for="(project, index) in content[currentLanguage].projects.items" :key="index" 
                         class="project-card bg-white rounded-lg overflow-hidden shadow-md">
                        <div class="h-48 bg-gray-200 flex items-center justify-center">
                            <i class="fas fa-laptop-code text-gray-400 text-4xl"></i>
                        </div>
                        <div class="p-6">
                            <h3 class="text-xl font-semibold mb-2">{{ project.title }}</h3>
                            <p class="text-gray-600 mb-4" :class="currentLanguage === 'ar' ? 'arabic-text' : ''">{{ project.description }}</p>
                            <div class="flex flex-wrap gap-2 mb-4">
                                <span v-for="(tech, techIndex) in project.technologies" :key="techIndex" 
                                      class="bg-green-100 text-green-800 text-xs px-2 py-1 rounded">
                                    {{ tech }}
                                </span>
                            </div>
                            <div class="flex space-x-3">
                                <a :href="project.liveLink" class="text-green-600 hover:text-green-800 flex items-center">
                                    <i class="fas fa-external-link-alt mr-1"></i>
                                    <span>{{ content[currentLanguage].projects.live }}</span>
                                </a>
                                <a :href="project.codeLink" class="text-gray-600 hover:text-gray-800 flex items-center">
                                    <i class="fab fa-github mr-1"></i>
                                    <span>{{ content[currentLanguage].projects.code }}</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact -->
        <section id="contact" class="py-16 bg-white">
            <div class="container mx-auto px-4">
                <h2 class="text-3xl font-bold text-center mb-12">{{ content[currentLanguage].contact.title }}</h2>
                
                <div class="flex flex-col md:flex-row gap-8 max-w-5xl mx-auto">
                    <div class="md:w-1/2">
                        <form @submit.prevent="submitForm" class="space-y-6">
                            <div>
                                <label for="name" class="block text-gray-700 mb-2">{{ content[currentLanguage].contact.form.name }}</label>
                                <input type="text" id="name" v-model="contactForm.name" required
                                       class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500">
                            </div>
                            <div>
                                <label for="email" class="block text-gray-700 mb-2">{{ content[currentLanguage].contact.form.email }}</label>
                                <input type="email" id="email" v-model="contactForm.email" required
                                       class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500">
                            </div>
                            <div>
                                <label for="message" class="block text-gray-700 mb-2">{{ content[currentLanguage].contact.form.message }}</label>
                                <textarea id="message" v-model="contactForm.message" rows="5" required
                                          class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-green-500"></textarea>
                            </div>
                            <button type="submit" class="bg-green-500 hover:bg-green-600 text-white px-6 py-3 rounded-lg font-medium transition-colors w-full">
                                {{ content[currentLanguage].contact.form.submit }}
                            </button>
                        </form>
                    </div>
                    
                    <div class="md:w-1/2">
                        <div class="bg-green-50 p-6 rounded-lg h-full">
                            <h3 class="text-xl font-semibold mb-6">{{ content[currentLanguage].contact.info.title }}</h3>
                            <div class="space-y-4">
                                <div class="flex items-start">
                                    <i class="fas fa-envelope text-green-500 mt-1 mr-3"></i>
                                    <div>
                                        <p class="font-medium">{{ content[currentLanguage].contact.info.email }}</p>
                                        <p class="text-gray-600">linasaif333@gmail.com</p>
                                    </div>
                                </div>
                                <div class="flex items-start">
                                    <i class="fas fa-phone text-green-500 mt-1 mr-3"></i>
                                    <div>
                                        <p class="font-medium">{{ content[currentLanguage].contact.info.phone }}</p>
                                        <p class="text-gray-600">774503532</p>
                                    </div>
                                </div>
                                <div class="flex items-start">
                                    <i class="fas fa-map-marker-alt text-green-500 mt-1 mr-3"></i>
                                    <div>
                                        <p class="font-medium">{{ content[currentLanguage].contact.info.location }}</p>
                                        <p class="text-gray-600">Taiz, Yemen</p>
                                    </div>
                                </div>
                            </div>
                            
                            <div class="mt-8">
                                <h4 class="font-medium mb-4">{{ content[currentLanguage].contact.social }}</h4>
                                <div class="flex space-x-4">
                                    <a href="#" class="text-gray-600 hover:text-green-600">
                                        <i class="fab fa-linkedin text-2xl"></i>
                                    </a>
                                    <a href="#" class="text-gray-600 hover:text-green-600">
                                        <i class="fab fa-github text-2xl"></i>
                                    </a>
                                    <a href="#" class="text-gray-600 hover:text-green-600">
                                        <i class="fab fa-twitter text-2xl"></i>
                                    </a>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="bg-gray-800 text-white py-8">
            <div class="container mx-auto px-4 text-center">
                <p>{{ content[currentLanguage].footer.copyright }}</p>
                <p class="mt-2 text-gray-400">{{ content[currentLanguage].footer.designed }}</p>
            </div>
        </footer>
    </div>

    <script>
        const { createApp, ref } = Vue;
        
        createApp({
            setup() {
                const currentLanguage = ref('en');
                
                const content = {
                    en: {
                        nav: {
                            brand: "Lina Farhan",
                            links: [
                                { text: "Home", href: "#" },
                                { text: "About", href: "#about" },
                                { text: "Skills", href: "#skills" },
                                { text: "Experience", href: "#experience" },
                                { text: "Education", href: "#education" },
                                { text: "Projects", href: "#projects" },
                                { text: "Contact", href: "#contact" }
                            ]
                        },
                        hero: {
                            name: "Lina Farhan Dabwan Saif Al-Sharabi",
                            title: "IT Engineer | Project Management Enthusiast | Web Developer",
                            description: "Passionate IT Engineer from Taiz, Yemen with expertise in software development, teaching, and project management. Committed to creating sustainable technology solutions.",
                            cta: "View My Work",
                            contact: "Contact Me"
                        },
                        about: {
                            title: "About Me",
                            bio: "I am an Information Technology Engineer from Taiz, Yemen with a passion for technology, teaching, and empowering development projects. I graduated from Taiz University in 2019 with a Very Good GPA, ranking 5th in my class. My professional journey includes software development, IT systems management, teaching computer science, and project coordination.",
                            education: {
                                title: "Education",
                                items: [
                                    { degree: "Bachelor's in IT Engineering", institution: "Taiz University", year: "2019" },
                                    { degree: "English Diploma", institution: "Leadership Institute", year: "2021" },
                                    { degree: "Graphics Diploma", institution: "Youth Leadership Institute", year: "2020" }
                                ]
                            }
                        },
                        skills: {
                            title: "Skills & Expertise",
                            technical: {
                                title: "Technical Skills",
                                items: [
                                    { name: "HTML/CSS", level: 90 },
                                    { name: "JavaScript", level: 85 },
                                    { name: "Vue.js", level: 80 },
                                    { name: "Laravel/PHP", level: 75 },
                                    { name: "MySQL", level: 80 },
                                    { name: "Node.js", level: 70 },
                                    { name: "Git/GitHub", level: 85 },
                                    { name: "UI/UX Design", level: 75 }
                                ]
                            },
                            soft: {
                                title: "Soft Skills",
                                items: [
                                    "Teamwork", "Problem Solving", "Project Planning", 
                                    "Communication", "Leadership", "Adaptability"
                                ]
                            }
                        },
                        experience: {
                            title: "Professional Experience",
                            items: [
                                {
                                    position: "Software Engineer",
                                    company: "Saba Foundation for Development",
                                    period: "2025",
                                    description: "Developed and enhanced digital systems, improved UX/UI design, applied Git and project management methods."
                                },
                                {
                                    position: "Computer Teacher",
                                    company: "Al-Nibras Private Schools",
                                    period: "2020",
                                    description: "Taught computer subjects, prepared tests, managed data digitally."
                                },
                                {
                                    position: "IT Intern",
                                    company: "Sabafon",
                                    period: "2019",
                                    description: "Worked on network management, help desk, and system maintenance."
                                },
                                {
                                    position: "Trainee",
                                    company: "Yemeni Bank for Reconstruction and Development",
                                    period: "2024",
                                    description: "Worked across customer service, remittance, and credit departments."
                                }
                            ]
                        },
                        education: {
                            title: "Education & Training",
                            items: [
                                {
                                    degree: "Bachelor's in IT Engineering",
                                    institution: "Taiz University",
                                    year: "2019",
                                    details: "Graduated with Very Good GPA, ranked 5th in class"
                                },
                                {
                                    degree: "English Diploma",
                                    institution: "Leadership Institute",
                                    year: "2021",
                                    details: "Advanced English language and communication skills"
                                },
                                {
                                    degree: "Graphics Diploma",
                                    institution: "Youth Leadership Institute",
                                    year: "2020",
                                    details: "Graphic design and visual communication"
                                }
                            ]
                        },
                        certifications: {
                            title: "Certifications & Courses",
                            items: [
                                { name: "ICDL Certification", issuer: "ICDL Foundation", year: "2021" },
                                { name: "English Diploma", issuer: "Leadership Institute", year: "2021" },
                                { name: "English Diploma", issuer: "Various Institutes", year: "2013, 2020" },
                                { name: "Project Management Course", issuer: "Professional Training", year: "2022" },
                                { name: "Accounting Course", issuer: "Professional Training", year: "2022" },
                                { name: "Marketing Course", issuer: "Professional Training", year: "2022" }
                            ]
                        },
                        projects: {
                            title: "My Projects",
                            live: "Live Demo",
                            code: "Source Code",
                            items: [
                                {
                                    title: "E-Commerce Platform",
                                    description: "A full-stack e-commerce solution with payment integration and admin dashboard.",
                                    technologies: ["Vue.js", "Laravel", "MySQL", "Tailwind CSS"],
                                    liveLink: "#",
                                    codeLink: "#"
                                },
                                {
                                    title: "School Management System",
                                    description: "Digital platform for managing student records, attendance, and academic performance.",
                                    technologies: ["PHP", "MySQL", "JavaScript", "Bootstrap"],
                                    liveLink: "#",
                                    codeLink: "#"
                                },
                                {
                                    title: "Portfolio Website",
                                    description: "Responsive personal portfolio with bilingual support and modern design.",
                                    technologies: ["Vue.js", "Tailwind CSS", "JavaScript"],
                                    liveLink: "#",
                                    codeLink: "#"
                                }
                            ]
                        },
                        contact: {
                            title: "Get In Touch",
                            form: {
                                name: "Name",
                                email: "Email",
                                message: "Message",
                                submit: "Send Message"
                            },
                            info: {
                                title: "Contact Information",
                                email: "Email",
                                phone: "Phone",
                                location: "Location"
                            },
                            social: "Follow Me"
                        },
                        footer: {
                            copyright: "© 2025 Lina Farhan. All Rights Reserved.",
                            designed: "Designed with passion for technology and sustainability"
                        }
                    },
                    ar: {
                        nav: {
                            brand: "لينا فرحان",
                            links: [
                                { text: "الرئيسية", href: "#" },
                                { text: "عنّي", href: "#about" },
                                { text: "المهارات", href: "#skills" },
                                { text: "الخبرة", href: "#experience" },
                                { text: "التعليم", href: "#education" },
                                { text: "المشاريع", href: "#projects" },
                                { text: "اتصل بي", href: "#contact" }
                            ]
                        },
                        hero: {
                            name: "لينا فرحان دبوان سيف الشريبي",
                            title: "مهندسة تقنية معلومات | مهتمة بإدارة المشاريع | مطورة ويب",
                            description: "مهندسة تقنية معلومات شغوفة من تعز، اليمن، مع خبرة في تطوير البرمجيات، التدريس، وإدارة المشاريع. ملتزمة بإنشاء حلول تكنولوجية مستدامة.",
                            cta: "شاهد أعمالي",
                            contact: "اتصل بي"
                        },
                        about: {
                            title: "عنّي",
                            bio: "أنا مهندسة تقنية معلومات من تعز، اليمن، شغوفة بالتكنولوجيا، التدريس، وتمكين مشاريع التنمية. تخرجت من جامعة تعز عام 2019 بمعدل جيد جداً، وحصلت على المرتبة الخامسة في دفعتي. تشمل رحلتي المهنية تطوير البرمجيات، إدارة أنظمة تقنية المعلومات، تدريس علوم الحاسوب، وتنسيق المشاريع.",
                            education: {
                                title: "التعليم",
                                items: [
                                    { degree: "بكالوريوس في هندسة تقنية المعلومات", institution: "جامعة تعز", year: "2019" },
                                    { degree: "دبلوم اللغة الإنجليزية", institution: "معهد القيادة", year: "2021" },
                                    { degree: "دبلوم الجرافيكس", institution: "معهد القيادة الشبابي", year: "2020" }
                                ]
                            }
                        },
                        skills: {
                            title: "المهارات والخبرات",
                            technical: {
                                title: "المهارات التقنية",
                                items: [
                                    { name: "HTML/CSS", level: 90 },
                                    { name: "JavaScript", level: 85 },
                                    { name: "Vue.js", level: 80 },
                                    { name: "Laravel/PHP", level: 75 },
                                    { name: "MySQL", level: 80 },
                                    { name: "Node.js", level: 70 },
                                    { name: "Git/GitHub", level: 85 },
                                    { name: "تصميم واجهات المستخدم", level: 75 }
                                ]
                            },
                            soft: {
                                title: "المهارات الشخصية",
                                items: [
                                    "العمل الجماعي", "حل المشكلات", "تخطيط المشاريع", 
                                    "التواصل", "القيادة", "القدرة على التكيف"
                                ]
                            }
                        },
                        experience: {
                            title: "الخبرة المهنية",
                            items: [
                                {
                                    position: "مهندسة برمجيات",
                                    company: "مؤسسة سبأ للتنمية",
                                    period: "2025",
                                    description: "طورت وعززت الأنظمة الرقمية، حسّنت تصميم واجهات المستخدم، طبقّت Git وأساليب إدارة المشاريع."
                                },
                                {
                                    position: "مدرسة حاسوب",
                                    company: "مدارس النبراس الخاصة",
                                    period: "2020",
                                    description: "درّست مواد الحاسوب، أعددت الاختبارات، أدركت البيانات رقمياً."
                                },
                                {
                                    position: "متدربة تقنية معلومات",
                                    company: "صبا فون",
                                    period: "2019",
                                    description: "عملت في إدارة الشبكات، خدمة العملاء، وصيانة الأنظمة."
                                },
                                {
                                    position: "متدربة",
                                    company: "البنك اليمني للإنشاء والتعمير",
                                    period: "2024",
                                    description: "عملت عبر أقسام خدمة العملاء، التحويلات، والائتمان."
                                }
                            ]
                        },
                        education: {
                            title: "التعليم والتدريب",
                            items: [
                                {
                                    degree: "بكالوريوس في هندسة تقنية المعلومات",
                                    institution: "جامعة تعز",
                                    year: "2019",
                                    details: "تخرجت بمعدل جيد جداً، وحصلت على المرتبة الخامسة في الدفعة"
                                },
                                {
                                    degree: "دبلوم اللغة الإنجليزية",
                                    institution: "معهد القيادة",
                                    year: "2021",
                                    details: "مهارات متقدمة في اللغة الإنجليزية والتواصل"
                                },
                                {
                                    degree: "دبلوم الجرافيكس",
                                    institution: "معهد القيادة الشبابي",
                                    year: "2020",
                                    details: "تصميم الجرافيك والتواصل البصري"
                                }
                            ]
                        },
                        certifications: {
                            title: "الشهادات والدورات",
                            items: [
                                { name: "شهادة ICDL", issuer: "مؤسسة ICDL", year: "2021" },
                                { name: "دبلوم اللغة الإنجليزية", issuer: "معهد القيادة", year: "2021" },
                                { name: "دبلوم اللغة الإنجليزية", issuer: "معاهد متنوعة", year: "2013, 2020" },
                                { name: "دورة إدارة المشاريع", issuer: "تدريب مهني", year: "2022" },
                                { name: "دورة محاسبة", issuer: "تدريب مهني", year: "2022" },
                                { name: "دورة تسويق", issuer: "تدريب مهني", year: "2022" }
                            ]
                        },
                        projects: {
                            title: "مشاريعي",
                            live: "عرض مباشر",
                            code: "الكود المصدري",
                            items: [
                                {
                                    title: "منصة تجارة إلكترونية",
                                    description: "حل تجارة إلكترونية كامل مع دمج الدفع ولوحة تحكم للمسؤول.",
                                    technologies: ["Vue.js", "Laravel", "MySQL", "Tailwind CSS"],
                                    liveLink: "#",
                                    codeLink: "#"
                                },
                                {
                                    title: "نظام إدارة المدارس",
                                    description: "منصة رقمية لإدارة سجلات الطلاب، الحضور، والأداء الأكاديمي.",
                                    technologies: ["PHP", "MySQL", "JavaScript", "Bootstrap"],
                                    liveLink: "#",
                                    codeLink: "#"
                                },
                                {
                                    title: "موقع بورتفوليو",
                                    description: "بورتفوليو شخصي متجاوب مع دعم ثنائي اللغة وتصميم عصري.",
                                    technologies: ["Vue.js", "Tailwind CSS", "JavaScript"],
                                    liveLink: "#",
                                    codeLink: "#"
                                }
                            ]
                        },
                        contact: {
                            title: "تواصل معي",
                            form: {
                                name: "الاسم",
                                email: "البريد الإلكتروني",
                                message: "الرسالة",
                                submit: "إرسال الرسالة"
                            },
                            info: {
                                title: "معلومات الاتصال",
                                email: "البريد الإلكتروني",
                                phone: "الهاتف",
                                location: "الموقع"
                            },
                            social: "تابعني"
                        },
                        footer: {
                            copyright: "© 2025 لينا فرحان. جميع الحقوق محفوظة.",
                            designed: "مصمم بشغف للتكنولوجيا والاستدامة"
                        }
                    }
                };
                
                const contactForm = ref({
                    name: '',
                    email: '',
                    message: ''
                });
                
                const submitForm = () => {
                    // In a real application, this would send the form data to a Laravel backend
                    alert(currentLanguage.value === 'en' 
                        ? 'Thank you for your message! I will get back to you soon.' 
                        : 'شكراً على رسالتك! سأعود إليك قريباً.');
                    contactForm.value = { name: '', email: '', message: '' };
                };
                
                return {
                    currentLanguage,
                    content,
                    contactForm,
                    submitForm
                };
            }
        }).mount('#app');
    </script>
</body>
</html>

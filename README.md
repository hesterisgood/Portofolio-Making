# Portofolio-Making
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hester 赵书渊 | Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@300;400;700&family=Noto+Sans+SC:wght@300;400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#FF6B35',
                        primaryDark: '#E55A2B',
                        secondary: '#F7F7F7',
                        dark: '#2D3436',
                        gray: '#636E72',
                        lightGray: '#B2BEC3'
                    },
                    fontFamily: {
                        sans: ['"Noto Sans SC"', 'Nunito', 'sans-serif'],
                        nunito: ['Nunito', 'sans-serif']
                    },
                    screens: {
                        sm: '360px',
                        md: '768px',
                        lg: '1200px'
                    }
                }
            }
        }
    </script>
    <style type="text/tailwindcss">
        @layer utilities {
            .font-light-cn {
                font-family: 'Noto Sans SC', sans-serif;
                font-weight: 300;
            }
            .font-regular-cn {
                font-family: 'Noto Sans SC', sans-serif;
                font-weight: 400;
            }
            .font-bold-cn {
                font-family: 'Noto Sans SC', sans-serif;
                font-weight: 700;
            }
            .font-light-en {
                font-family: 'Nunito', sans-serif;
                font-weight: 300;
            }
            .font-regular-en {
                font-family: 'Nunito', sans-serif;
                font-weight: 400;
            }
            .font-bold-en {
                font-family: 'Nunito', sans-serif;
                font-weight: 700;
            }
            .scroll-hidden::-webkit-scrollbar {
                display: none;
            }
            .scroll-hidden {
                -ms-overflow-style: none;
                scrollbar-width: none;
            }
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Noto Sans SC', 'Nunito', sans-serif;
            font-weight: 300;
            color: #2D3436;
        }

        .fade-in {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 0.6s ease, transform 0.6s ease;
        }

        .fade-in.active {
            opacity: 1;
            transform: translateY(0);
        }

        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card-hover:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(255, 107, 53, 0.15);
        }

        .btn-primary {
            background: linear-gradient(135deg, #FF6B35 0%, #E55A2B 100%);
            transition: all 0.3s ease;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(255, 107, 53, 0.3);
        }

        .timeline-line {
            position: absolute;
            left: 24px;
            top: 0;
            bottom: 0;
            width: 2px;
            background: linear-gradient(180deg, #FF6B35 0%, #F7F7F7 100%);
        }

        @media (min-width: 768px) {
            .timeline-line {
                left: 50%;
                transform: translateX(-50%);
            }
        }

        .modal-enter {
            opacity: 0;
            transform: scale(0.9);
        }

        .modal-enter-active {
            opacity: 1;
            transform: scale(1);
            transition: opacity 0.3s ease, transform 0.3s ease;
        }

        .modal-exit {
            opacity: 1;
            transform: scale(1);
        }

        .modal-exit-active {
            opacity: 0;
            transform: scale(0.9);
            transition: opacity 0.3s ease, transform 0.3s ease;
        }
    </style>
</head>
<body class="bg-white">
    <nav id="navbar" class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md shadow-sm transition-all duration-300">
        <div class="max-w-[1200px] mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 md:h-20">
                <div class="flex items-center space-x-2">
                    <i class="fas fa-bullhorn text-primary text-xl"></i>
                    <span class="font-bold-cn text-lg text-dark hidden sm:block">Portfolio</span>
                </div>

                <div class="hidden md:flex items-center space-x-8">
                    <a href="#hero" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">首页</a>
                    <a href="#about" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">关于我</a>
                    <a href="#experience" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">工作经历</a>
                    <a href="#portfolio" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">项目作品集</a>
                    <a href="#skills" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">技能</a>
                    <a href="#education" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">教育背景</a>
                    <a href="#contact" class="nav-link font-regular-cn text-dark hover:text-primary transition-colors">联系方式</a>
                </div>

                <div class="flex items-center space-x-4">
                    <button id="lang-btn" class="font-regular-en text-sm text-gray hover:text-primary transition-colors px-3 py-1 rounded-full border border-lightGray hover:border-primary">
                        EN
                    </button>
                    <button id="mobile-menu-btn" class="md:hidden p-2 text-dark hover:text-primary">
                        <i class="fas fa-bars text-xl"></i>
                    </button>
                </div>
            </div>
        </div>

        <div id="mobile-menu" class="md:hidden bg-white border-t border-lightGray hidden">
            <div class="px-4 py-4 space-y-3">
                <a href="#hero" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">首页</a>
                <a href="#about" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">关于我</a>
                <a href="#experience" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">工作经历</a>
                <a href="#portfolio" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">项目作品集</a>
                <a href="#skills" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">技能</a>
                <a href="#education" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">教育背景</a>
                <a href="#contact" class="block font-regular-cn text-dark hover:text-primary transition-colors py-2">联系方式</a>
            </div>
        </div>
    </nav>

    <section id="hero" class="min-h-screen flex flex-col justify-center items-center px-4 pt-20 relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-br from-primary/5 via-white to-secondary/30"></div>
        <div class="absolute top-20 right-10 w-64 h-64 bg-primary/10 rounded-full blur-3xl"></div>
        <div class="absolute bottom-20 left-10 w-48 h-48 bg-primary/5 rounded-full blur-2xl"></div>
        
        <div class="relative z-10 text-center max-w-4xl mx-auto">
            <div id="current-date" class="font-regular-en text-primary text-lg md:text-xl mb-6">2026年7月</div>
            <h1 id="hero-title" class="font-bold-cn text-3xl md:text-5xl lg:text-6xl text-dark mb-6 leading-tight">
                互联网社交媒体营销策划师<br>
                <span class="text-primary">正在寻找新机会</span>
            </h1>
            <p id="hero-subtitle" class="font-light-cn text-gray text-lg md:text-xl max-w-2xl mx-auto leading-relaxed">
                用创意驱动增长，用数据优化策略。专注于打造具有影响力的社交媒体营销方案。
            </p>
            <div class="mt-10 flex flex-col sm:flex-row items-center justify-center space-y-4 sm:space-y-0 sm:space-x-6">
                <a href="#portfolio" class="btn-primary text-white font-regular-cn px-8 py-3 rounded-full">查看作品集</a>
                <a href="#contact" class="border-2 border-primary text-primary font-regular-cn px-8 py-3 rounded-full hover:bg-primary hover:text-white transition-all">联系我</a>
            </div>
        </div>
        
        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 animate-bounce">
            <a href="#about" class="text-gray hover:text-primary transition-colors">
                <i class="fas fa-chevron-down text-2xl"></i>
            </a>
        </div>
    </section>

    <section id="about" class="py-20 md:py-32 px-4 bg-white">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-16">
                <h2 id="about-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">关于我</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="fade-in">
                    <div class="aspect-square max-w-md mx-auto md:mx-0 rounded-2xl overflow-hidden shadow-lg">
                        <img src="https://placehold.co/400x400/FF6B35/FFFFFF?text=Marketing+Strategist" alt="Profile" class="w-full h-full object-cover">
                    </div>
                </div>
                
                <div class="fade-in">
                    <h3 id="about-subtitle" class="font-bold-cn text-xl text-dark mb-6">职业背景概述</h3>
                    <p id="about-content" class="font-light-cn text-gray leading-relaxed mb-6">
                        3年互联网社交媒体营销策划经验，曾服务过多家知名品牌，包括3C家电、美妆护肤、食品饮料等行业。擅长抖音/B 站/小红书等 social 平台的营销策略撰写、行业 showcase 包装，从内容创意到数据分析，再到根据投放效果给出策略优化，形成完整的营销闭环。
                    </p>
                    <p id="about-content-2" class="font-light-cn text-gray leading-relaxed mb-8">
                        核心能力包括：内容创意策划、数据驱动的策略优化、KOL资源整合与管理、跨部门协同推进能力
                    </p>
                    
                    <div class="grid grid-cols-3 gap-4">
                        <div class="text-center p-4 bg-secondary rounded-xl">
                            <div class="font-bold-en text-2xl text-primary mb-1">5+</div>
                            <div id="stat-1" class="font-light-cn text-sm text-gray">年从业经验</div>
                        </div>
                        <div class="text-center p-4 bg-secondary rounded-xl">
                            <div class="font-bold-en text-2xl text-primary mb-1">50+</div>
                            <div id="stat-2" class="font-light-cn text-sm text-gray">成功案例</div>
                        </div>
                        <div class="text-center p-4 bg-secondary rounded-xl">
                            <div class="font-bold-en text-2xl text-primary mb-1">20+</div>
                            <div id="stat-3" class="font-light-cn text-sm text-gray">服务品牌</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="experience" class="py-20 md:py-32 px-4 bg-secondary">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-16">
                <h2 id="experience-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">工作经历</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="relative">
                <div class="timeline-line"></div>
                
                <div class="space-y-12">
                    <div class="relative pl-16 md:pl-0 md:flex md:items-center">
                        <div class="absolute left-0 md:left-1/2 md:transform md:-translate-x-1/2 w-12 h-12 bg-primary rounded-full flex items-center justify-center text-white z-10">
                            <i class="fas fa-briefcase"></i>
                        </div>
                        <div class="md:w-1/2 md:pr-12 md:text-right fade-in">
                            <div id="exp-1-date" class="font-regular-en text-sm text-gray mb-1">2024 - 至今</div>
                            <h3 id="exp-1-company" class="font-bold-cn text-lg text-dark mb-1">某知名互联网公司</h3>
                            <h4 id="exp-1-position" class="font-regular-cn text-primary mb-3">社交媒体营销策划经理</h4>
                            <p id="exp-1-desc" class="font-light-cn text-gray text-sm leading-relaxed">
                                负责公司旗下多个品牌的社交媒体策略制定与执行，带领团队完成年度营销目标，实现品牌曝光量增长150%，互动率提升80%。
                            </p>
                        </div>
                        <div class="md:w-1/2 md:hidden"></div>
                    </div>
                    
                    <div class="relative pl-16 md:pl-0 md:flex md:items-center">
                        <div class="absolute left-0 md:left-1/2 md:transform md:-translate-x-1/2 w-12 h-12 bg-primary rounded-full flex items-center justify-center text-white z-10">
                            <i class="fas fa-building"></i>
                        </div>
                        <div class="md:w-1/2 md:hidden"></div>
                        <div class="md:w-1/2 md:pl-12 fade-in">
                            <div id="exp-2-date" class="font-regular-en text-sm text-gray mb-1">2022 - 2024</div>
                            <h3 id="exp-2-company" class="font-bold-cn text-lg text-dark mb-1">某4A广告公司</h3>
                            <h4 id="exp-2-position" class="font-regular-cn text-primary mb-3">社交媒体策划师</h4>
                            <p id="exp-2-desc" class="font-light-cn text-gray text-sm leading-relaxed">
                                服务美妆、快消行业客户，策划并执行多个大型品牌活动，包括新品上市、节日营销、跨界合作等，客户满意度95%以上。
                            </p>
                        </div>
                    </div>
                    
                    <div class="relative pl-16 md:pl-0 md:flex md:items-center">
                        <div class="absolute left-0 md:left-1/2 md:transform md:-translate-x-1/2 w-12 h-12 bg-primary rounded-full flex items-center justify-center text-white z-10">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                        <div class="md:w-1/2 md:pr-12 md:text-right fade-in">
                            <div id="exp-3-date" class="font-regular-en text-sm text-gray mb-1">2021 - 2022</div>
                            <h3 id="exp-3-company" class="font-bold-cn text-lg text-dark mb-1">某电商平台</h3>
                            <h4 id="exp-3-position" class="font-regular-cn text-primary mb-3">内容运营专员（实习）</h4>
                            <p id="exp-3-desc" class="font-light-cn text-gray text-sm leading-relaxed">
                                负责平台内容策划与运营，参与多个电商大促活动的内容筹备，学习数据驱动的内容优化方法，为后续职业发展奠定基础。
                            </p>
                        </div>
                        <div class="md:w-1/2 md:hidden"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="portfolio" class="py-20 md:py-32 px-4 bg-white">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-12">
                <h2 id="portfolio-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">项目作品集</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="flex flex-wrap justify-center gap-3 mb-12">
                <button class="filter-btn active px-4 py-2 bg-primary text-white font-regular-cn rounded-full text-sm" data-filter="all">全部</button>
                <button class="filter-btn px-4 py-2 bg-secondary text-gray font-regular-cn rounded-full text-sm hover:bg-primary hover:text-white transition-colors" data-filter="social">社交媒体营销</button>
                <button class="filter-btn px-4 py-2 bg-secondary text-gray font-regular-cn rounded-full text-sm hover:bg-primary hover:text-white transition-colors" data-filter="event">活动策划</button>
                <button class="filter-btn px-4 py-2 bg-secondary text-gray font-regular-cn rounded-full text-sm hover:bg-primary hover:text-white transition-colors" data-filter="content">内容创意</button>
                <button class="filter-btn px-4 py-2 bg-secondary text-gray font-regular-cn rounded-full text-sm hover:bg-primary hover:text-white transition-colors" data-filter="data">数据分析</button>
            </div>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="social">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FF6B35/FFFFFF?text=Xiaohongshu+Campaign" alt="Project 1" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-1-title" class="font-bold-cn text-lg text-dark mb-2">小红书品牌种草营销</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">小红书</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">KOL合作</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="0">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="event">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/E55A2B/FFFFFF?text=Brand+Event+Planning" alt="Project 2" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-2-title" class="font-bold-cn text-lg text-dark mb-2">品牌新品发布会策划</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">活动策划</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">线下活动</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="1">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="content">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FF8C42/FFFFFF?text=Video+Content+Creation" alt="Project 3" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-3-title" class="font-bold-cn text-lg text-dark mb-2">抖音短视频内容矩阵</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">抖音</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">视频内容</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="2">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="social">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FFA500/FFFFFF?text=WeChat+Marketing" alt="Project 4" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-4-title" class="font-bold-cn text-lg text-dark mb-2">微信公众号运营策略</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">微信</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">内容运营</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="3">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="data">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FFB347/FFFFFF?text=Data+Analytics" alt="Project 5" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-5-title" class="font-bold-cn text-lg text-dark mb-2">营销数据监测与优化</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">数据分析</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">策略优化</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="4">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md" data-category="event">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FFCC00/FFFFFF?text=Festival+Campaign" alt="Project 6" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-6-title" class="font-bold-cn text-lg text-dark mb-2">双11电商大促营销</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">电商营销</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">活动策划</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="5">查看详情</button>
                    </div>
                </div>
                
                <div class="portfolio-card card-hover bg-white rounded-xl overflow-hidden shadow-md col-span-1 sm:col-span-2 lg:col-span-1" data-category="content">
                    <div class="aspect-video overflow-hidden">
                        <img src="https://placehold.co/600x340/FFD700/FFFFFF?text=Creative+Campaign" alt="Project 7" class="w-full h-full object-cover">
                    </div>
                    <div class="p-5">
                        <h3 id="proj-7-title" class="font-bold-cn text-lg text-dark mb-2">品牌IP形象创意设计</h3>
                        <div class="flex flex-wrap gap-2 mb-3">
                            <span class="px-2 py-1 bg-primary/10 text-primary text-xs rounded-full">创意设计</span>
                            <span class="px-2 py-1 bg-secondary text-gray text-xs rounded-full">品牌建设</span>
                        </div>
                        <button class="view-project-btn w-full btn-primary text-white font-regular-cn py-2 rounded-lg text-sm" data-index="6">查看详情</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="skills" class="py-20 md:py-32 px-4 bg-secondary">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-16">
                <h2 id="skills-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">技能与工具</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-6">
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fab fa-weixin text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-1-title" class="font-bold-cn text-dark mb-2">社交媒体管理</h3>
                    <p id="skill-1-desc" class="font-light-cn text-gray text-sm">微博/微信/抖音/小红书</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-pen-nib text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-2-title" class="font-bold-cn text-dark mb-2">内容创作</h3>
                    <p id="skill-2-desc" class="font-light-cn text-gray text-sm">文案/脚本/策划方案</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-chart-line text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-3-title" class="font-bold-cn text-dark mb-2">数据分析</h3>
                    <p id="skill-3-desc" class="font-light-cn text-gray text-sm">Excel/Google Analytics</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-ad text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-4-title" class="font-bold-cn text-dark mb-2">广告投放</h3>
                    <p id="skill-4-desc" class="font-light-cn text-gray text-sm">巨量引擎/微信广告</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-search text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-5-title" class="font-bold-cn text-dark mb-2">SEO/SEM</h3>
                    <p id="skill-5-desc" class="font-light-cn text-gray text-sm">关键词优化/搜索营销</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-video text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-6-title" class="font-bold-cn text-dark mb-2">视频剪辑</h3>
                    <p id="skill-6-desc" class="font-light-cn text-gray text-sm">Premiere/剪映</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-users text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-7-title" class="font-bold-cn text-dark mb-2">KOL管理</h3>
                    <p id="skill-7-desc" class="font-light-cn text-gray text-sm">资源整合/合作洽谈</p>
                </div>
                
                <div class="skill-card fade-in bg-white p-6 rounded-xl text-center shadow-sm hover:shadow-md transition-shadow">
                    <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4">
                        <i class="fas fa-paint-brush text-primary text-2xl"></i>
                    </div>
                    <h3 id="skill-8-title" class="font-bold-cn text-dark mb-2">视觉设计</h3>
                    <p id="skill-8-desc" class="font-light-cn text-gray text-sm">Photoshop/Figma</p>
                </div>
            </div>
        </div>
    </section>

    <section id="education" class="py-20 md:py-32 px-4 bg-white">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-16">
                <h2 id="education-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">教育背景</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="max-w-2xl mx-auto space-y-8">
                <div class="fade-in flex items-start space-x-6 p-6 bg-secondary rounded-xl">
                    <div class="flex-shrink-0 w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center">
                        <i class="fas fa-university text-primary text-xl"></i>
                    </div>
                    <div>
                        <div id="edu-1-date" class="font-regular-en text-sm text-gray mb-1">2017 - 2021</div>
                        <h3 id="edu-1-school" class="font-bold-cn text-lg text-dark mb-1">某知名大学</h3>
                        <p id="edu-1-major" class="font-regular-cn text-primary">市场营销专业</p>
                        <p id="edu-1-desc" class="font-light-cn text-gray text-sm mt-2">学士学位，主修市场营销、消费者行为学、广告学等课程。</p>
                    </div>
                </div>
                
                <div class="fade-in flex items-start space-x-6 p-6 bg-secondary rounded-xl">
                    <div class="flex-shrink-0 w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center">
                        <i class="fas fa-book-open text-primary text-xl"></i>
                    </div>
                    <div>
                        <div id="edu-2-date" class="font-regular-en text-sm text-gray mb-1">2021 - 2022</div>
                        <h3 id="edu-2-school" class="font-bold-cn text-lg text-dark mb-1">行业培训</h3>
                        <p id="edu-2-major" class="font-regular-cn text-primary">社交媒体营销进阶课程</p>
                        <p id="edu-2-desc" class="font-light-cn text-gray text-sm mt-2">完成抖音、小红书平台营销认证课程，获得相关资格证书。</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="py-20 md:py-32 px-4 bg-secondary">
        <div class="max-w-[1200px] mx-auto">
            <div class="text-center mb-16">
                <h2 id="contact-title" class="font-bold-cn text-3xl md:text-4xl text-dark mb-4">联系方式</h2>
                <div class="w-16 h-1 bg-primary mx-auto rounded-full"></div>
            </div>
            
            <div class="grid md:grid-cols-2 gap-12">
                <div class="fade-in">
                    <h3 id="contact-form-title" class="font-bold-cn text-xl text-dark mb-6">发送消息</h3>
                    <form id="contact-form" action="https://formspree.io/f/your-form-id" method="POST" class="space-y-4">
                        <div>
                            <label id="form-name-label" class="block font-regular-cn text-dark mb-2">姓名</label>
                            <input type="text" name="name" class="w-full px-4 py-3 rounded-lg border border-lightGray focus:border-primary focus:outline-none transition-colors" placeholder="请输入您的姓名">
                        </div>
                        <div>
                            <label id="form-email-label" class="block font-regular-cn text-dark mb-2">邮箱</label>
                            <input type="email" name="email" class="w-full px-4 py-3 rounded-lg border border-lightGray focus:border-primary focus:outline-none transition-colors" placeholder="请输入您的邮箱">
                        </div>
                        <div>
                            <label id="form-message-label" class="block font-regular-cn text-dark mb-2">留言内容</label>
                            <textarea name="message" rows="4" class="w-full px-4 py-3 rounded-lg border border-lightGray focus:border-primary focus:outline-none transition-colors resize-none" placeholder="请输入您的留言"></textarea>
                        </div>
                        <button type="submit" class="btn-primary w-full text-white font-regular-cn py-3 rounded-lg">发送消息</button>
                    </form>
                </div>
                
                <div class="fade-in">
                    <h3 id="contact-info-title" class="font-bold-cn text-xl text-dark mb-6">联系信息</h3>
                    <div class="space-y-6">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center">
                                <i class="fas fa-envelope text-primary"></i>
                            </div>
                            <div>
                                <p id="contact-email-label" class="font-light-cn text-gray text-sm">邮箱</p>
                                <a href="mailto:hello@example.com" class="font-regular-cn text-dark hover:text-primary transition-colors">hello@example.com</a>
                            </div>
                        </div>
                        
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center">
                                <i class="fas fa-phone text-primary"></i>
                            </div>
                            <div>
                                <p id="contact-phone-label" class="font-light-cn text-gray text-sm">电话</p>
                                <a href="tel:+8612345678900" class="font-regular-cn text-dark hover:text-primary transition-colors">+86 123 4567 8900</a>
                            </div>
                        </div>
                        
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center">
                                <i class="fas fa-map-marker-alt text-primary"></i>
                            </div>
                            <div>
                                <p id="contact-location-label" class="font-light-cn text-gray text-sm">地址</p>
                                <p class="font-regular-cn text-dark">北京市朝阳区</p>
                            </div>
                        </div>
                        
                        <div>
                            <p id="contact-social-label" class="font-light-cn text-gray text-sm mb-3">社交媒体</p>
                            <div class="flex space-x-4">
                                <a href="#" class="w-10 h-10 bg-primary/10 rounded-full flex items-center justify-center text-primary hover:bg-primary hover:text-white transition-colors">
                                    <i class="fab fa-linkedin"></i>
                                </a>
                                <a href="#" class="w-10 h-10 bg-primary/10 rounded-full flex items-center justify-center text-primary hover:bg-primary hover:text-white transition-colors">
                                    <i class="fab fa-weixin"></i>
                                </a>
                                <a href="#" class="w-10 h-10 bg-primary/10 rounded-full flex items-center justify-center text-primary hover:bg-primary hover:text-white transition-colors">
                                    <i class="fab fa-weibo"></i>
                                </a>
                                <a href="#" class="w-10 h-10 bg-primary/10 rounded-full flex items-center justify-center text-primary hover:bg-primary hover:text-white transition-colors">
                                    <i class="fab fa-douyin"></i>
                                </a>
                            </div>
                        </div>
                        
                        <div>
                            <a href="#" class="inline-flex items-center space-x-2 btn-primary text-white font-regular-cn px-6 py-3 rounded-lg">
                                <i class="fas fa-download"></i>
                                <span id="download-resume">下载简历PDF</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <footer class="bg-dark text-white py-8 px-4">
        <div class="max-w-[1200px] mx-auto text-center">
            <p id="footer-text" class="font-light-cn text-gray mb-4">© 2026 社交媒体营销策划师 | 保留所有权利</p>
            <p class="font-light-en text-gray text-sm">Designed with <i class="fas fa-heart text-primary"></i> by Marketing Strategist</p>
        </div>
    </footer>

    <div id="project-modal" class="fixed inset-0 z-[100] bg-black/60 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-4xl w-full max-h-[90vh] overflow-y-auto scroll-hidden">
            <div class="relative">
                <button id="close-modal-btn" class="absolute top-4 right-4 w-10 h-10 bg-secondary rounded-full flex items-center justify-center text-gray hover:text-primary transition-colors z-10">
                    <i class="fas fa-times"></i>
                </button>
                <div id="modal-cover" class="aspect-video w-full"></div>
            </div>
            
            <div class="p-6 md:p-8">
                <h3 id="modal-title" class="font-bold-cn text-2xl md:text-3xl text-dark mb-2"></h3>
                <div id="modal-tags" class="flex flex-wrap gap-2 mb-6"></div>
                
                <div class="space-y-6">
                    <div>
                        <h4 id="modal-bg-title" class="font-bold-cn text-lg text-dark mb-3 flex items-center">
                            <i class="fas fa-info-circle text-primary mr-2"></i>项目背景
                        </h4>
                        <p id="modal-bg" class="font-light-cn text-gray leading-relaxed"></p>
                    </div>
                    
                    <div>
                        <h4 id="modal-think-title" class="font-bold-cn text-lg text-dark mb-3 flex items-center">
                            <i class="fas fa-lightbulb text-primary mr-2"></i>案前思考
                        </h4>
                        <p id="modal-think" class="font-light-cn text-gray leading-relaxed"></p>
                    </div>
                    
                    <div>
                        <h4 id="modal-solution-title" class="font-bold-cn text-lg text-dark mb-3 flex items-center">
                            <i class="fas fa-presentation text-primary mr-2"></i>方案展示
                        </h4>
                        <div class="grid md:grid-cols-2 gap-4">
                            <div class="aspect-video bg-secondary rounded-xl flex items-center justify-center">
                                <i class="fas fa-image text-primary/30 text-4xl"></i>
                            </div>
                            <div class="aspect-video bg-secondary rounded-xl flex items-center justify-center">
                                <i class="fas fa-image text-primary/30 text-4xl"></i>
                            </div>
                        </div>
                    </div>
                    
                    <div>
                        <h4 id="modal-result-title" class="font-bold-cn text-lg text-dark mb-3 flex items-center">
                            <i class="fas fa-trophy text-primary mr-2"></i>项目成果
                        </h4>
                        <p id="modal-result" class="font-light-cn text-gray leading-relaxed"></p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        const translations = {
            zh: {
                nav: {
                    home: '首页',
                    about: '关于我',
                    experience: '工作经历',
                    portfolio: '项目作品集',
                    skills: '技能',
                    education: '教育背景',
                    contact: '联系方式'
                },
                hero: {
                    title: '互联网社交媒体营销策划师<br><span class="text-primary">正在寻找新机会</span>',
                    subtitle: '用创意驱动增长，用数据优化策略。专注于打造具有影响力的社交媒体营销方案。'
                },
                about: {
                    title: '关于我',
                    subtitle: '职业背景概述',
                    content: '拥有5年互联网社交媒体营销策划经验，曾服务过多家知名品牌，包括消费电子、美妆护肤、食品饮料等行业。擅长制定全渠道营销策略，从内容创意到数据分析，再到投放优化，形成完整的营销闭环。',
                    content2: '核心能力包括：社交媒体平台运营（微博、微信、抖音、小红书）、品牌活动策划、内容创意策划、数据驱动的策略优化、KOL资源整合与管理。',
                    stat1: '年从业经验',
                    stat2: '成功案例',
                    stat3: '服务品牌'
                },
                experience: {
                    title: '工作经历',
                    exp1: {
                        date: '2024 - 至今',
                        company: '某知名互联网公司',
                        position: '社交媒体营销策划经理',
                        desc: '负责公司旗下多个品牌的社交媒体策略制定与执行，带领团队完成年度营销目标，实现品牌曝光量增长150%，互动率提升80%。'
                    },
                    exp2: {
                        date: '2022 - 2024',
                        company: '某4A广告公司',
                        position: '社交媒体策划师',
                        desc: '服务美妆、快消行业客户，策划并执行多个大型品牌活动，包括新品上市、节日营销、跨界合作等，客户满意度95%以上。'
                    },
                    exp3: {
                        date: '2021 - 2022',
                        company: '某电商平台',
                        position: '内容运营专员（实习）',
                        desc: '负责平台内容策划与运营，参与多个电商大促活动的内容筹备，学习数据驱动的内容优化方法，为后续职业发展奠定基础。'
                    }
                },
                portfolio: {
                    title: '项目作品集',
                    projects: [
                        {
                            title: '小红书品牌种草营销',
                            tags: ['小红书', 'KOL合作'],
                            bg: '某美妆品牌希望通过小红书平台提升品牌知名度和产品销量，目标受众为18-35岁女性用户。',
                            think: '分析竞品在小红书的内容策略，发现用户更关注真实测评和使用体验分享。决定采用"头部KOL+腰部KOC+素人"的矩阵式种草策略，结合产品卖点创作场景化内容。',
                            result: '活动期间共发布笔记500+篇，获得曝光量3000万+，互动量150万+，产品搜索量提升200%，直接带动销售额增长80%。'
                        },
                        {
                            title: '品牌新品发布会策划',
                            tags: ['活动策划', '线下活动'],
                            bg: '某消费电子品牌发布年度旗舰产品，需要策划一场融合线上线下的发布会活动，提升品牌影响力。',
                            think: '将发布会设计为"科技+艺术"主题，邀请科技媒体、行业KOL和核心用户到场，同时通过多个平台同步直播。设计沉浸式体验区，让用户近距离感受产品魅力。',
                            result: '线下到场人数500+，线上直播观看量突破500万，相关话题登上微博热搜TOP10，新品预售首日销量创历史新高。'
                        },
                        {
                            title: '抖音短视频内容矩阵',
                            tags: ['抖音', '视频内容'],
                            bg: '某食品品牌希望在抖音建立品牌内容矩阵，提升品牌年轻化形象，吸引Z世代用户。',
                            think: '分析抖音热门内容趋势，确定"剧情短视频+产品植入+直播带货"的内容策略。创作系列情景剧，将产品自然融入剧情中，同时打造品牌专属IP形象。',
                            result: '账号粉丝增长至100万+，累计播放量5亿+，单条视频最高播放量突破2000万，直播带货转化率提升150%。'
                        },
                        {
                            title: '微信公众号运营策略',
                            tags: ['微信', '内容运营'],
                            bg: '某教育品牌希望提升微信公众号的粉丝活跃度和转化率，建立私域流量池。',
                            think: '重新定位公众号内容方向，从单纯的资讯推送转变为"干货分享+互动活动+用户故事"的综合内容体系。设计用户成长体系，增强用户粘性。',
                            result: '公众号粉丝增长50%，文章平均阅读量提升200%，用户转化率提升300%，私域社群用户活跃度保持在30%以上。'
                        },
                        {
                            title: '营销数据监测与优化',
                            tags: ['数据分析', '策略优化'],
                            bg: '某电商品牌希望通过数据驱动的方式优化营销策略，提升营销ROI。',
                            think: '建立完整的数据监测体系，覆盖全渠道营销数据。通过A/B测试不断优化广告投放策略、内容形式和用户触达方式。',
                            result: '营销ROI提升250%，广告成本降低40%，用户获取成本降低60%，品牌整体营销效率大幅提升。'
                        },
                        {
                            title: '双11电商大促营销',
                            tags: ['电商营销', '活动策划'],
                            bg: '某零售品牌备战双11大促，需要制定整合营销策略，实现销量突破。',
                            think: '将双11活动分为预热期、爆发期和返场期三个阶段，每个阶段设计不同的营销玩法。整合社交媒体、直播、短视频等多种渠道，形成营销合力。',
                            result: '双11期间销售额突破10亿，同比增长180%，品牌曝光量突破10亿，新增用户数突破500万。'
                        },
                        {
                            title: '品牌IP形象创意设计',
                            tags: ['创意设计', '品牌建设'],
                            bg: '某茶饮品牌希望打造专属品牌IP形象，增强品牌辨识度和用户情感连接。',
                            think: '结合品牌调性和目标用户喜好，设计可爱、时尚的IP形象。将IP形象融入产品包装、门店设计和营销活动中，形成完整的品牌视觉体系。',
                            result: 'IP形象推出后迅速走红，相关表情包下载量突破100万，品牌搜索量提升150%，社交媒体互动量提升200%，成为品牌重要的无形资产。'
                        }
                    ]
                },
                skills: {
                    title: '技能与工具',
                    skills: [
                        { title: '社交媒体管理', desc: '微博/微信/抖音/小红书' },
                        { title: '内容创作', desc: '文案/脚本/策划方案' },
                        { title: '数据分析', desc: 'Excel/Google Analytics' },
                        { title: '广告投放', desc: '巨量引擎/微信广告' },
                        { title: 'SEO/SEM', desc: '关键词优化/搜索营销' },
                        { title: '视频剪辑', desc: 'Premiere/剪映' },
                        { title: 'KOL管理', desc: '资源整合/合作洽谈' },
                        { title: '视觉设计', desc: 'Photoshop/Figma' }
                    ]
                },
                education: {
                    title: '教育背景',
                    edu1: {
                        date: '2017 - 2021',
                        school: '某知名大学',
                        major: '市场营销专业',
                        desc: '学士学位，主修市场营销、消费者行为学、广告学等课程。'
                    },
                    edu2: {
                        date: '2021 - 2022',
                        school: '行业培训',
                        major: '社交媒体营销进阶课程',
                        desc: '完成抖音、小红书平台营销认证课程，获得相关资格证书。'
                    }
                },
                contact: {
                    title: '联系方式',
                    formTitle: '发送消息',
                    formName: '姓名',
                    formEmail: '邮箱',
                    formMessage: '留言内容',
                    infoTitle: '联系信息',
                    email: '邮箱',
                    phone: '电话',
                    location: '地址',
                    social: '社交媒体',
                    downloadResume: '下载简历PDF'
                },
                footer: {
                    text: '© 2026 社交媒体营销策划师 | 保留所有权利'
                }
            },
            en: {
                nav: {
                    home: 'Home',
                    about: 'About',
                    experience: 'Experience',
                    portfolio: 'Portfolio',
                    skills: 'Skills',
                    education: 'Education',
                    contact: 'Contact'
                },
                hero: {
                    title: 'Social Media Marketing Strategist<br><span class="text-primary">Seeking New Opportunities</span>',
                    subtitle: 'Driving growth with creativity, optimizing strategies with data. Focused on building impactful social media marketing solutions.'
                },
                about: {
                    title: 'About Me',
                    subtitle: 'Professional Background',
                    content: '5+ years of experience in internet social media marketing planning. Has served numerous well-known brands across consumer electronics, beauty & skincare, food & beverage industries. Expert in developing omnichannel marketing strategies, from content creativity to data analysis and campaign optimization, forming a complete marketing loop.',
                    content2: 'Core competencies include: Social media platform management (Weibo, WeChat, Douyin, Xiaohongshu), brand event planning, content creative planning, data-driven strategy optimization, KOL resource integration & management.',
                    stat1: 'Years of Experience',
                    stat2: 'Successful Cases',
                    stat3: 'Brands Served'
                },
                experience: {
                    title: 'Work Experience',
                    exp1: {
                        date: '2024 - Present',
                        company: 'A Well-known Internet Company',
                        position: 'Social Media Marketing Planning Manager',
                        desc: 'Responsible for social media strategy development and execution for multiple brands under the company. Led the team to achieve annual marketing targets, increasing brand exposure by 150% and engagement rate by 80%.'
                    },
                    exp2: {
                        date: '2022 - 2024',
                        company: 'A Top 4A Advertising Agency',
                        position: 'Social Media Planner',
                        desc: 'Served beauty and FMCG clients, planned and executed multiple large-scale brand campaigns including new product launches, holiday marketing, and cross-industry collaborations. Client satisfaction rate exceeded 95%.'
                    },
                    exp3: {
                        date: '2021 - 2022',
                        company: 'An E-commerce Platform',
                        position: 'Content Operations Specialist (Intern)',
                        desc: 'Responsible for platform content planning and operations, participated in content preparation for multiple e-commerce promotion events. Learned data-driven content optimization methods, laying a solid foundation for future career development.'
                    }
                },
                portfolio: {
                    title: 'Portfolio',
                    projects: [
                        {
                            title: 'Xiaohongshu Brand Marketing Campaign',
                            tags: ['Xiaohongshu', 'KOL Collaboration'],
                            bg: 'A beauty brand aimed to increase brand awareness and product sales through Xiaohongshu, targeting female users aged 18-35.',
                            think: 'Analyzed competitors\' content strategies on Xiaohongshu and found users valued authentic reviews and usage experiences. Adopted a matrix seeding strategy combining "top KOLs + mid-tier KOCs + regular users", creating scenario-based content around product selling points.',
                            result: 'Over 500 notes published during the campaign, generating 30M+ impressions, 1.5M+ engagements. Product search volume increased by 200%, directly driving 80% sales growth.'
                        },
                        {
                            title: 'Brand New Product Launch Event',
                            tags: ['Event Planning', 'Offline Event'],
                            bg: 'A consumer electronics brand launching its annual flagship product, requiring an integrated online-offline launch event to boost brand influence.',
                            think: 'Designed the launch with a "Technology + Art" theme, inviting tech media, industry KOLs, and core users to attend, with simultaneous live streaming across multiple platforms. Created immersive experience zones for users to experience the product up close.',
                            result: '500+ offline attendees, 5M+ online live views, related topics trending TOP 10 on Weibo. New product pre-sales hit a record high on the first day.'
                        },
                        {
                            title: 'Douyin Short Video Content Matrix',
                            tags: ['Douyin', 'Video Content'],
                            bg: 'A food brand aimed to build a brand content matrix on Douyin, enhance brand youthfulness, and attract Gen Z users.',
                            think: 'Analyzed trending content on Douyin and established a content strategy combining "drama short videos + product integration + live commerce". Created a series of situational dramas with natural product placements and developed an exclusive brand IP character.',
                            result: 'Account followers grew to 1M+, total views exceeded 500M, highest single video views broke 20M, live commerce conversion rate increased by 150%.'
                        },
                        {
                            title: 'WeChat Official Account Operation Strategy',
                            tags: ['WeChat', 'Content Operations'],
                            bg: 'An education brand aimed to increase fan engagement and conversion on its WeChat official account, building a private domain traffic pool.',
                            think: 'Repositioned the official account content direction from pure information push to a comprehensive content system of "valuable content + interactive activities + user stories". Designed a user growth system to enhance user stickiness.',
                            result: 'Official account followers increased by 50%, average article views increased by 200%, user conversion rate increased by 300%, private community user activity maintained above 30%.'
                        },
                        {
                            title: 'Marketing Data Monitoring & Optimization',
                            tags: ['Data Analysis', 'Strategy Optimization'],
                            bg: 'An e-commerce brand aimed to optimize marketing strategies through data-driven approaches and improve marketing ROI.',
                            think: 'Established a comprehensive data monitoring system covering omnichannel marketing data. Continuously optimized ad targeting, content formats, and user touchpoints through A/B testing.',
                            result: 'Marketing ROI increased by 250%, advertising costs decreased by 40%, customer acquisition costs decreased by 60%, overall brand marketing efficiency significantly improved.'
                        },
                        {
                            title: 'Double 11 E-commerce Promotion Marketing',
                            tags: ['E-commerce Marketing', 'Event Planning'],
                            bg: 'A retail brand preparing for Double 11 promotion, requiring an integrated marketing strategy to achieve sales breakthrough.',
                            think: 'Divided the Double 11 campaign into three phases: pre-heat, peak, and encore, with different marketing tactics for each phase. Integrated social media, live streaming, short videos, and other channels to form marketing synergy.',
                            result: 'Double 11 sales exceeded 1B RMB, representing 180% YoY growth. Brand exposure exceeded 1B, new user acquisition exceeded 5M.'
                        },
                        {
                            title: 'Brand IP Character Creative Design',
                            tags: ['Creative Design', 'Brand Building'],
                            bg: 'A tea beverage brand aimed to create an exclusive brand IP character, enhancing brand recognition and emotional connection with users.',
                            think: 'Designed a cute and fashionable IP character that aligns with brand tone and target user preferences. Integrated the IP character into product packaging, store design, and marketing campaigns, forming a complete brand visual system.',
                            result: 'IP character went viral after launch, related stickers downloaded over 1M times, brand search volume increased by 150%, social media engagement increased by 200%, becoming an important intangible asset for the brand.'
                        }
                    ]
                },
                skills: {
                    title: 'Skills & Tools',
                    skills: [
                        { title: 'Social Media Management', desc: 'Weibo/WeChat/Douyin/Xiaohongshu' },
                        { title: 'Content Creation', desc: 'Copywriting/Script/Planning' },
                        { title: 'Data Analysis', desc: 'Excel/Google Analytics' },
                        { title: 'Ad Campaigns', desc: 'ByteDance Ads/WeChat Ads' },
                        { title: 'SEO/SEM', desc: 'Keyword Optimization/Search Marketing' },
                        { title: 'Video Editing', desc: 'Premiere/CapCut' },
                        { title: 'KOL Management', desc: 'Resource Integration/Negotiation' },
                        { title: 'Visual Design', desc: 'Photoshop/Figma' }
                    ]
                },
                education: {
                    title: 'Education',
                    edu1: {
                        date: '2017 - 2021',
                        school: 'A Well-known University',
                        major: 'Marketing',
                        desc: 'Bachelor Degree, majored in Marketing, Consumer Behavior, Advertising, etc.'
                    },
                    edu2: {
                        date: '2021 - 2022',
                        school: 'Industry Training',
                        major: 'Advanced Social Media Marketing Course',
                        desc: 'Completed Douyin and Xiaohongshu platform marketing certification courses, obtained relevant qualifications.'
                    }
                },
                contact: {
                    title: 'Contact',
                    formTitle: 'Send Message',
                    formName: 'Name',
                    formEmail: 'Email',
                    formMessage: 'Message',
                    infoTitle: 'Contact Information',
                    email: 'Email',
                    phone: 'Phone',
                    location: 'Location',
                    social: 'Social Media',
                    downloadResume: 'Download Resume PDF'
                },
                footer: {
                    text: '© 2026 Social Media Marketing Strategist | All Rights Reserved'
                }
            }
        };

        let currentLang = 'zh';

        function updateDate() {
            const now = new Date();
            const year = now.getFullYear();
            const month = now.getMonth() + 1;
            const dateEl = document.getElementById('current-date');
            
            if (currentLang === 'zh') {
                dateEl.textContent = `${year}年${month}月`;
            } else {
                const monthNames = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
                dateEl.textContent = `${monthNames[month - 1]} ${year}`;
            }
        }

        function switchLanguage() {
            currentLang = currentLang === 'zh' ? 'en' : 'zh';
            const langBtn = document.getElementById('lang-btn');
            langBtn.textContent = currentLang === 'zh' ? 'EN' : '中';
            
            renderContent();
            updateDate();
        }

        function renderContent() {
            const t = translations[currentLang];
            
            document.querySelectorAll('.nav-link').forEach((link, index) => {
                const keys = ['home', 'about', 'experience', 'portfolio', 'skills', 'education', 'contact'];
                link.textContent = t.nav[keys[index]];
            });

            document.getElementById('hero-title').innerHTML = t.hero.title;
            document.getElementById('hero-subtitle').textContent = t.hero.subtitle;
            
            document.getElementById('about-title').textContent = t.about.title;
            document.getElementById('about-subtitle').textContent = t.about.subtitle;
            document.getElementById('about-content').textContent = t.about.content;
            document.getElementById('about-content-2').textContent = t.about.content2;
            document.getElementById('stat-1').textContent = t.about.stat1;
            document.getElementById('stat-2').textContent = t.about.stat2;
            document.getElementById('stat-3').textContent = t.about.stat3;
            
            document.getElementById('experience-title').textContent = t.experience.title;
            document.getElementById('exp-1-date').textContent = t.experience.exp1.date;
            document.getElementById('exp-1-company').textContent = t.experience.exp1.company;
            document.getElementById('exp-1-position').textContent = t.experience.exp1.position;
            document.getElementById('exp-1-desc').textContent = t.experience.exp1.desc;
            document.getElementById('exp-2-date').textContent = t.experience.exp2.date;
            document.getElementById('exp-2-company').textContent = t.experience.exp2.company;
            document.getElementById('exp-2-position').textContent = t.experience.exp2.position;
            document.getElementById('exp-2-desc').textContent = t.experience.exp2.desc;
            document.getElementById('exp-3-date').textContent = t.experience.exp3.date;
            document.getElementById('exp-3-company').textContent = t.experience.exp3.company;
            document.getElementById('exp-3-position').textContent = t.experience.exp3.position;
            document.getElementById('exp-3-desc').textContent = t.experience.exp3.desc;
            
            document.getElementById('portfolio-title').textContent = t.portfolio.title;
            t.portfolio.projects.forEach((project, index) => {
                const titleEl = document.getElementById(`proj-${index + 1}-title`);
                if (titleEl) titleEl.textContent = project.title;
            });
            
            document.getElementById('skills-title').textContent = t.skills.title;
            t.skills.skills.forEach((skill, index) => {
                const titleEl = document.getElementById(`skill-${index + 1}-title`);
                const descEl = document.getElementById(`skill-${index + 1}-desc`);
                if (titleEl) titleEl.textContent = skill.title;
                if (descEl) descEl.textContent = skill.desc;
            });
            
            document.getElementById('education-title').textContent = t.education.title;
            document.getElementById('edu-1-date').textContent = t.education.edu1.date;
            document.getElementById('edu-1-school').textContent = t.education.edu1.school;
            document.getElementById('edu-1-major').textContent = t.education.edu1.major;
            document.getElementById('edu-1-desc').textContent = t.education.edu1.desc;
            document.getElementById('edu-2-date').textContent = t.education.edu2.date;
            document.getElementById('edu-2-school').textContent = t.education.edu2.school;
            document.getElementById('edu-2-major').textContent = t.education.edu2.major;
            document.getElementById('edu-2-desc').textContent = t.education.edu2.desc;
            
            document.getElementById('contact-title').textContent = t.contact.title;
            document.getElementById('contact-form-title').textContent = t.contact.formTitle;
            document.getElementById('form-name-label').textContent = t.contact.formName;
            document.getElementById('form-email-label').textContent = t.contact.formEmail;
            document.getElementById('form-message-label').textContent = t.contact.formMessage;
            document.getElementById('contact-info-title').textContent = t.contact.infoTitle;
            document.getElementById('contact-email-label').textContent = t.contact.email;
            document.getElementById('contact-phone-label').textContent = t.contact.phone;
            document.getElementById('contact-location-label').textContent = t.contact.location;
            document.getElementById('contact-social-label').textContent = t.contact.social;
            document.getElementById('download-resume').textContent = t.contact.downloadResume;
            
            document.getElementById('footer-text').textContent = t.footer.text;
            
            document.getElementById('modal-bg-title').textContent = currentLang === 'zh' ? '项目背景' : 'Project Background';
            document.getElementById('modal-think-title').textContent = currentLang === 'zh' ? '案前思考' : 'Pre-campaign Thinking';
            document.getElementById('modal-solution-title').textContent = currentLang === 'zh' ? '方案展示' : 'Solution Presentation';
            document.getElementById('modal-result-title').textContent = currentLang === 'zh' ? '项目成果' : 'Project Results';
            
            document.querySelectorAll('.filter-btn').forEach((btn, index) => {
                const filterLabels = currentLang === 'zh' 
                    ? ['全部', '社交媒体营销', '活动策划', '内容创意', '数据分析']
                    : ['All', 'Social Media', 'Event Planning', 'Content', 'Data Analysis'];
                btn.textContent = filterLabels[index];
            });
            
            document.querySelectorAll('.view-project-btn').forEach(btn => {
                btn.textContent = currentLang === 'zh' ? '查看详情' : 'View Details';
            });
        }

        function openProjectModal(index) {
            const t = translations[currentLang];
            const project = t.portfolio.projects[index];
            
            document.getElementById('modal-title').textContent = project.title;
            
            const tagsContainer = document.getElementById('modal-tags');
            tagsContainer.innerHTML = '';
            project.tags.forEach(tag => {
                const span = document.createElement('span');
                span.className = 'px-3 py-1 bg-primary/10 text-primary text-sm rounded-full';
                span.textContent = tag;
                tagsContainer.appendChild(span);
            });
            
            document.getElementById('modal-bg').textContent = project.bg;
            document.getElementById('modal-think').textContent = project.think;
            document.getElementById('modal-result').textContent = project.result;
            
            const modal = document.getElementById('project-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            
            document.body.style.overflow = 'hidden';
        }

        function closeProjectModal() {
            const modal = document.getElementById('project-modal');
            modal.classList.remove('flex');
            modal.classList.add('hidden');
            
            document.body.style.overflow = '';
        }

        function filterProjects(category) {
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active', 'bg-primary', 'text-white');
                btn.classList.add('bg-secondary', 'text-gray');
            });
            
            const activeBtn = document.querySelector(`.filter-btn[data-filter="${category}"]`);
            activeBtn.classList.remove('bg-secondary', 'text-gray');
            activeBtn.classList.add('active', 'bg-primary', 'text-white');
            
            document.querySelectorAll('.portfolio-card').forEach(card => {
                if (category === 'all' || card.dataset.category === category) {
                    card.style.display = 'block';
                } else {
                    card.style.display = 'none';
                }
            });
        }

        function initScrollAnimations() {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('active');
                    }
                });
            }, {
                threshold: 0.1
            });
            
            document.querySelectorAll('.fade-in').forEach(el => {
                observer.observe(el);
            });
        }

        function initNavbarScroll() {
            const navbar = document.getElementById('navbar');
            
            window.addEventListener('scroll', () => {
                if (window.scrollY > 50) {
                    navbar.classList.add('shadow-md');
                    navbar.classList.remove('shadow-sm');
                } else {
                    navbar.classList.remove('shadow-md');
                    navbar.classList.add('shadow-sm');
                }
            });
        }

        function initMobileMenu() {
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            
            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            
            document.querySelectorAll('#mobile-menu a').forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });
        }

        document.addEventListener('DOMContentLoaded', () => {
            updateDate();
            
            document.getElementById('lang-btn').addEventListener('click', switchLanguage);
            
            document.querySelectorAll('.view-project-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    const index = parseInt(btn.dataset.index);
                    openProjectModal(index);
                });
            });
            
            document.getElementById('close-modal-btn').addEventListener('click', closeProjectModal);
            
            document.getElementById('project-modal').addEventListener('click', (e) => {
                if (e.target === document.getElementById('project-modal')) {
                    closeProjectModal();
                }
            });
            
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    filterProjects(btn.dataset.filter);
                });
            });
            
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') {
                    closeProjectModal();
                }
            });
            
            initScrollAnimations();
            initNavbarScroll();
            initMobileMenu();
        });

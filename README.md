<!DOCTYPE html>
<html lang="th" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ProService - บริการมืออาชีพ รวดเร็ว ไว้ใจได้</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts - Inter & Prompt -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Prompt', 'Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-blue-500 selection:text-white">

    <!-- Navigation Bar -->
    <header class="fixed top-0 left-0 right-0 z-50 bg-white/80 backdrop-blur-md border-b border-slate-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
            <!-- Logo -->
            <a href="#" class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-blue-600 to-indigo-600 flex items-center justify-center text-white shadow-md shadow-blue-500/20">
                    <i class="fa-solid fa-bolt-lightning text-lg"></i>
                </div>
                <span class="text-xl font-bold bg-gradient-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">ProService</span>
            </a>

            <!-- Desktop Nav Links -->
            <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-slate-600">
                <a href="#services" class="hover:text-blue-600 transition">บริการและราคา</a>
                <a href="#features" class="hover:text-blue-600 transition">จุดเด่นของเรา</a>
                <a href="#testimonials" class="hover:text-blue-600 transition">รีวิวจากลูกค้า</a>
                <a href="#contact" class="hover:text-blue-600 transition">ติดต่อเรา</a>
            </nav>

            <!-- CTA Button -->
            <div class="hidden md:block">
                <a href="#contact" class="px-5 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-medium text-sm shadow-lg shadow-blue-600/25 transition transform hover:-translate-y-0.5">
                    จองคิวบริการ
                </a>
            </div>

            <!-- Mobile Menu Toggle Button -->
            <button id="menu-btn" class="md:hidden text-slate-600 hover:text-slate-900 focus:outline-none p-2">
                <i class="fa-solid fa-bars text-xl"></i>
            </button>
        </div>

        <!-- Mobile Menu Dropdown -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 space-y-3 shadow-xl">
            <a href="#services" class="block py-2 text-slate-600 hover:text-blue-600 font-medium">บริการและราคา</a>
            <a href="#features" class="block py-2 text-slate-600 hover:text-blue-600 font-medium">จุดเด่นของเรา</a>
            <a href="#testimonials" class="block py-2 text-slate-600 hover:text-blue-600 font-medium">รีวิวจากลูกค้า</a>
            <a href="#contact" class="block py-2 text-slate-600 hover:text-blue-600 font-medium">ติดต่อเรา</a>
            <div class="pt-2">
                <a href="#contact" class="block text-center w-full py-3 rounded-xl bg-blue-600 text-white font-medium shadow-md shadow-blue-600/20">
                    จองคิวบริการ
                </a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="pt-32 pb-20 md:pt-40 md:pb-28 overflow-hidden bg-gradient-to-b from-blue-50/50 via-white to-transparent">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center space-x-2 px-3.5 py-1.5 rounded-full bg-blue-50 border border-blue-100 text-blue-600 text-xs font-semibold uppercase tracking-wider">
                        <span class="w-2 h-2 rounded-full bg-blue-600 animate-pulse"></span>
                        <span>บริการมาตรฐานระดับมืออาชีพ</span>
                    </div>
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 leading-tight">
                        ยกระดับธุรกิจของคุณด้วย <span class="bg-gradient-to-r from-blue-600 to-indigo-600 bg-clip-text text-transparent">บริการคุณภาพสูง</span>
                    </h1>
                    <p class="text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed">
                        เราพร้อมดูแลคุณด้วยทีมงานมืออาชีพ ประสบการณ์สูง รวดเร็ว ตรงเวลา และรับประกันความพึงพอใจในทุกระดับราคาที่คุณเลือกได้
                    </p>
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                        <a href="#services" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-medium shadow-xl shadow-blue-600/30 transition transform hover:-translate-y-0.5 text-center">
                            ดูแพ็กเกจและราคา <i class="fa-solid fa-arrow-right ml-2 text-xs"></i>
                        </a>
                        <a href="#contact" class="w-full sm:w-auto px-8 py-4 rounded-xl bg-white hover:bg-slate-50 border border-slate-200 text-slate-700 font-medium transition text-center shadow-sm">
                            ปรึกษาฟรี / สอบถาม
                        </a>
                    </div>
                    <!-- Stats Quickview -->
                    <div class="grid grid-cols-3 gap-6 pt-8 border-t border-slate-100 max-w-lg mx-auto lg:mx-0">
                        <div>
                            <p class="text-2xl sm:text-3xl font-bold text-slate-900">500+</p>
                            <p class="text-xs sm:text-sm text-slate-500">งานสำเร็จ</p>
                        </div>
                        <div>
                            <p class="text-2xl sm:text-3xl font-bold text-slate-900">99%</p>
                            <p class="text-xs sm:text-sm text-slate-500">ลูกค้าพึงพอใจ</p>
                        </div>
                        <div>
                            <p class="text-2xl sm:text-3xl font-bold text-slate-900">5 ปี</p>
                            <p class="text-xs sm:text-sm text-slate-500">ประสบการณ์</p>
                        </div>
                    </div>
                </div>
                <div class="lg:col-span-5 relative">
                    <div class="absolute -inset-4 bg-gradient-to-tr from-blue-600/20 to-indigo-600/20 rounded-3xl blur-2xl -z-10"></div>
                    <div class="bg-white p-3 rounded-3xl shadow-2xl border border-slate-100 overflow-hidden">
                        <img src="https://placehold.co/600x450/e2e8f0/475569?text=ProService+Workspace" alt="Service Showcase" class="w-full h-auto rounded-2xl object-cover">
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services & Pricing Section -->
    <section id="services" class="py-20 bg-slate-100/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
                <h2 class="text-xs font-semibold text-blue-600 uppercase tracking-widest">Pricing Plans</h2>
                <h3 class="text-3xl sm:text-4xl font-bold text-slate-900">แพ็กเกจบริการและราคา</h3>
                <p class="text-slate-600 text-base">เลือกแพ็กเกจที่ตรงกับความต้องการและงบประมาณของคุณ พร้อมรับบริการที่ดีที่สุด</p>
            </div>

            <!-- Pricing Grid -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-stretch">
                
                <!-- Basic Plan -->
                <div class="bg-white rounded-3xl p-8 shadow-sm border border-slate-200 flex flex-col justify-between transition hover:shadow-xl hover:-translate-y-1">
                    <div>
                        <div class="inline-block px-3 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-semibold mb-6">BASIC</div>
                        <h4 class="text-xl font-bold text-slate-900 mb-2">เริ่มต้นใช้งาน</h4>
                        <p class="text-slate-500 text-sm mb-6">เหมาะสำหรับงานขนาดเล็ก รวดเร็ว และประหยัดงบ</p>
                        <div class="mb-6">
                            <span class="text-4xl font-extrabold text-slate-900">฿990</span>
                            <span class="text-slate-500 text-sm"> / ครั้ง</span>
                        </div>
                        <ul class="space-y-4 text-sm text-slate-600 mb-8 border-t border-slate-100 pt-6">
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ตรวจเช็กระบบพื้นฐาน</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ดำเนินการภายใน 24 ชม.</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> รับประกันงาน 7 วัน</li>
                            <li class="flex items-center text-slate-400"><i class="fa-solid fa-xmark mr-3"></i> ทีมซัพพอร์ตพิเศษ</li>
                        </ul>
                    </div>
                    <a href="#contact" class="block text-center py-3.5 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition">
                        เลือกแพ็กเกจนี้
                    </a>
                </div>

                <!-- Standard Plan (Highlighted) -->
                <div class="bg-white rounded-3xl p-8 shadow-xl border-2 border-blue-600 flex flex-col justify-between relative transition hover:-translate-y-1">
                    <div class="absolute -top-3.5 left-1/2 transform -translate-x-1/2 bg-blue-600 text-white text-xs font-bold uppercase tracking-wider py-1 px-4 rounded-full shadow-md">
                        ยอดนิยมสูงสุด
                    </div>
                    <div>
                        <div class="inline-block px-3 py-1 rounded-lg bg-blue-50 text-blue-600 text-xs font-semibold mb-6">STANDARD</div>
                        <h4 class="text-xl font-bold text-slate-900 mb-2">มืออาชีพเต็มรูปแบบ</h4>
                        <p class="text-slate-500 text-sm mb-6">เหมาะสำหรับธุรกิจหรือบุคคลที่ต้องการความเนี๊ยบและครอบคลุม</p>
                        <div class="mb-6">
                            <span class="text-4xl font-extrabold text-slate-900">฿2,990</span>
                            <span class="text-slate-500 text-sm"> / ครั้ง</span>
                        </div>
                        <ul class="space-y-4 text-sm text-slate-600 mb-8 border-t border-slate-100 pt-6">
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ตรวจเช็กระบบละเอียดรอบด้าน</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ดำเนินการเร่งด่วน (Priority)</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> รับประกันงาน 30 วัน</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ทีมซัพพอร์ตปรึกษาได้ตลอด</li>
                        </ul>
                    </div>
                    <a href="#contact" class="block text-center py-3.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm shadow-lg shadow-blue-600/30 transition">
                        เลือกแพ็กเกจนี้
                    </a>
                </div>

                <!-- Premium Plan -->
                <div class="bg-white rounded-3xl p-8 shadow-sm border border-slate-200 flex flex-col justify-between transition hover:shadow-xl hover:-translate-y-1">
                    <div>
                        <div class="inline-block px-3 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-semibold mb-6">PREMIUM</div>
                        <h4 class="text-xl font-bold text-slate-900 mb-2">วีไอพี / องค์กร</h4>
                        <p class="text-slate-500 text-sm mb-6">บริการระดับพรีเมียม ดูแลใกล้ชิดตลอด 24 ชั่วโมง</p>
                        <div class="mb-6">
                            <span class="text-4xl font-extrabold text-slate-900">฿5,990</span>
                            <span class="text-slate-500 text-sm"> / ครั้ง</span>
                        </div>
                        <ul class="space-y-4 text-sm text-slate-600 mb-8 border-t border-slate-100 pt-6">
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> บริการแบบครบวงจร VIP</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ดำเนินการทันทีทันใด</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> รับประกันงานขยายเวลา 90 วัน</li>
                            <li class="flex items-center"><i class="fa-solid fa-check text-emerald-500 mr-3"></i> ผู้เชี่ยวชาญดูแลส่วนตัว 1:1</li>
                        </ul>
                    </div>
                    <a href="#contact" class="block text-center py-3.5 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition">
                        เลือกแพ็กเกจนี้
                    </a>
                </div>

            </div>
        </div>
    </section>

    <!-- Why Choose Us Section -->
    <section id="features" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
                <h2 class="text-xs font-semibold text-blue-600 uppercase tracking-widest">Why Choose Us</h2>
                <h3 class="text-3xl sm:text-4xl font-bold text-slate-900">ทำไมลูกค้าถึงไว้วางใจเรา</h3>
                <p class="text-slate-600 text-base">เรามุ่งมั่นมอบประสบการณ์การบริการที่ดีที่สุด ด้วยจุดเด่นที่เราภูมิใจ</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Feature 1 -->
                <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 space-y-4 transition hover:bg-blue-50/50">
                    <div class="w-14 h-14 rounded-2xl bg-blue-600/10 text-blue-600 flex items-center justify-center text-xl font-bold">
                        <i class="fa-solid fa-shield-halved"></i>
                    </div>
                    <h4 class="text-xl font-bold text-slate-900">ไว้ใจได้ ปลอดภัย</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">ข้อมูลและชิ้นงานของคุณจะได้รับการดูแลอย่างปลอดภัยสูงสุดตามมาตรฐานสากล</p>
                </div>

                <!-- Feature 2 -->
                <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 space-y-4 transition hover:bg-blue-50/50">
                    <div class="w-14 h-14 rounded-2xl bg-blue-600/10 text-blue-600 flex items-center justify-center text-xl font-bold">
                        <i class="fa-solid fa-clock"></i>
                    </div>
                    <h4 class="text-xl font-bold text-slate-900">รวดเร็ว ตรงเวลา</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">ทำงานด้วยความเป็นมืออาชีพ ส่งมอบงานตรงตามกำหนดเวลา ไม่ปล่อยให้รอนาน</p>
                </div>

                <!-- Feature 3 -->
                <div class="p-8 rounded-3xl bg-slate-50 border border-slate-100 space-y-4 transition hover:bg-blue-50/50">
                    <div class="w-14 h-14 rounded-2xl bg-blue-600/10 text-blue-600 flex items-center justify-center text-xl font-bold">
                        <i class="fa-solid fa-headset"></i>
                    </div>
                    <h4 class="text-xl font-bold text-slate-900">ซัพพอร์ตตลอดเวลา</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">มีทีมงานคอยช่วยเหลือ ให้คำปรึกษา และแก้ไขปัญหาเฉพาะหน้าได้อย่างทันท่วงที</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials Section -->
    <section id="testimonials" class="py-20 bg-slate-100/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
                <h2 class="text-xs font-semibold text-blue-600 uppercase tracking-widest">Testimonials</h2>
                <h3 class="text-3xl sm:text-4xl font-bold text-slate-900">เสียงตอบรับจากลูกค้าจริง</h3>
                <p class="text-slate-600 text-base">ความประทับใจส่วนหนึ่งจากผู้ใช้บริการจริงกับเรา</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Testimonial 1 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 space-y-6 flex flex-col justify-between">
                    <p class="text-slate-600 text-sm italic leading-relaxed">"บริการรวดเร็วมากครับ เลือกแพ็กเกจ Standard ไป ทีมงานทำงานเนี๊ยบ ให้คำแนะนำดีเยี่ยม ประทับใจมากครับ"</p>
                    <div class="flex items-center space-x-4">
                        <img src="https://placehold.co/100x100/e2e8f0/475569?text=User+1" alt="Customer" class="w-12 h-12 rounded-full object-cover">
                        <div>
                            <p class="font-bold text-sm text-slate-900">คุณสมชาย ใจดี</p>
                            <p class="text-xs text-slate-500">เจ้าของธุรกิจส่วนตัว</p>
                        </div>
                    </div>
                </div>

                <!-- Testimonial 2 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 space-y-6 flex flex-col justify-between">
                    <p class="text-slate-600 text-sm italic leading-relaxed">"ตอนแรกกังวลว่าจะทันกำหนดไหม แต่ทางร้านจัดการให้รวดเร็วกว่าที่คิด แถมราคาคุ้มค่ามากๆ แนะนำเลยค่ะ"</p>
                    <div class="flex items-center space-x-4">
                        <img src="https://placehold.co/100x100/e2e8f0/475569?text=User+2" alt="Customer" class="w-12 h-12 rounded-full object-cover">
                        <div>
                            <p class="font-bold text-sm text-slate-900">คุณณิชา รักษ์ไทย</p>
                            <p class="text-xs text-slate-500">ฟรีลานซ์</p>
                        </div>
                    </div>
                </div>

                <!-- Testimonial 3 -->
                <div class="bg-white p-8 rounded-3xl shadow-sm border border-slate-200 space-y-6 flex flex-col justify-between">
                    <p class="text-slate-600 text-sm italic leading-relaxed">"บริการระดับพรีเมียมสมชื่อครับ ดูแลดีมาก มีปัญหาอะไรปรึกษาได้ตลอด ประทับใจการทำงานมากๆ ครับ"</p>
                    <div class="flex items-center space-x-4">
                        <img src="https://placehold.co/100x100/e2e8f0/475569?text=User+3" alt="Customer" class="w-12 h-12 rounded-full object-cover">
                        <div>
                            <p class="font-bold text-sm text-slate-900">คุณธน ภักดี</p>
                            <p class="text-xs text-slate-500">ผู้จัดการบริษัท</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                
                <!-- Left Info -->
                <div class="space-y-6">
                    <div class="inline-block px-3 py-1 rounded-full bg-blue-50 text-blue-600 text-xs font-semibold uppercase tracking-wider">
                        Get in Touch
                    </div>
                    <h3 class="text-3xl sm:text-4xl font-bold text-slate-900">พร้อมเริ่มต้นใช้งานหรือยัง? ติดต่อเราเลย</h3>
                    <p class="text-slate-600 text-base leading-relaxed">
                        หากมีข้อสงสัยหรือต้องการจองคิวบริการ สามารถกรอกแบบฟอร์มด้านข้าง หรือติดต่อเราผ่านช่องทางต่างๆ ได้ทันที ทีมงานพร้อมตอบกลับอย่างรวดเร็ว
                    </p>
                    
                    <div class="space-y-4 pt-4 text-slate-600">
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center text-lg">
                                <i class="fa-solid fa-phone"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400 font-medium">เบอร์โทรศัพท์</p>
                                <p class="font-bold text-slate-900">089-123-4567</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center text-lg">
                                <i class="fa-brands fa-line"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400 font-medium">Line Official</p>
                                <p class="font-bold text-slate-900">@proservice</p>
                            </div>
                        </div>
                        <div class="flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center text-lg">
                                <i class="fa-solid fa-envelope"></i>
                            </div>
                            <div>
                                <p class="text-xs text-slate-400 font-medium">อีเมล</p>
                                <p class="font-bold text-slate-900">contact@proservice.com</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Right Contact Form -->
                <div class="bg-slate-50 p-8 sm:p-10 rounded-3xl border border-slate-200 shadow-sm">
                    <form onsubmit="handleSubmit(event)" class="space-y-6">
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">ชื่อ - นามสกุลของคุณ</label>
                            <input type="text" required class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 focus:outline-none focus:border-blue-600 text-sm transition" placeholder="กรอกชื่อของคุณ">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">เบอร์โทรศัพท์ติดต่อ</label>
                            <input type="tel" required class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 focus:outline-none focus:border-blue-600 text-sm transition" placeholder="0891234567">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">เลือกแพ็กเกจบริการ</label>
                            <select class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 focus:outline-none focus:border-blue-600 text-sm transition">
                                <option>Basic Plan (฿990)</option>
                                <option selected>Standard Plan (฿2,990)</option>
                                <option>Premium Plan (฿5,990)</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-2">ข้อความเพิ่มเติม / รายละเอียดงาน</label>
                            <textarea rows="4" class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 focus:outline-none focus:border-blue-600 text-sm transition" placeholder="ระบุรายละเอียดเพิ่มเติม..."></textarea>
                        </div>
                        <button type="submit" class="w-full py-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm shadow-lg shadow-blue-600/30 transition">
                            ส่งข้อมูลจองบริการ
                        </button>
                    </form>
                </div>

            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-blue-600 flex items-center justify-center text-white">
                    <i class="fa-solid fa-bolt-lightning text-lg"></i>
                </div>
                <span class="text-xl font-bold">ProService</span>
            </div>
            <p class="text-sm text-slate-400 text-center md:text-left">
                © 2026 ProService. สงวนลิขสิทธิ์ทุกประการ. ออกแบบด้วยดีไซน์ที่ทันสมัย
            </p>
            <div class="flex space-x-4 text-slate-400">
                <a href="#" class="hover:text-white transition"><i class="fa-brands fa-facebook-f text-lg"></i></a>
                <a href="#" class="hover:text-white transition"><i class="fa-brands fa-line text-lg"></i></a>
                <a href="#" class="hover:text-white transition"><i class="fa-brands fa-instagram text-lg"></i></a>
            </div>
        </div>
    </footer>

    <!-- Notification Message Box (Custom modal instead of alert) -->
    <div id="msg-box" class="fixed inset-0 bg-black/50 backdrop-blur-sm z-50 flex items-center justify-center hidden">
        <div class="bg-white p-8 rounded-3xl max-w-sm w-full text-center space-y-4 shadow-2xl">
            <div class="w-16 h-16 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center text-2xl mx-auto">
                <i class="fa-solid fa-check"></i>
            </div>
            <h4 class="text-xl font-bold text-slate-900">ส่งข้อมูลสำเร็จ!</h4>
            <p class="text-slate-600 text-sm">เราได้รับข้อมูลการจองของคุณเรียบร้อยแล้ว ทีมงานจะติดต่อกลับโดยเร็วที่สุดครับ</p>
            <button onclick="closeMsgBox()" class="w-full py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm">
                ตกลง
            </button>
        </div>
    </div>

    <!-- JavaScript Interactions -->
    <script>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Amritha Kandharaj - Featured Projects</title>
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Framer Motion CDN -->
  <script src="https://cdn.jsdelivr.net/npm/framer-motion@11/dist/framer-motion.js"></script>
  
  <!-- React CDN -->
  <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
  
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
        'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
        sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      background: #F8FAFC;
    }
    
    .group:hover .group-hover\:opacity-100 {
      opacity: 1;
    }
    
    .backdrop-blur-xl {
      backdrop-filter: blur(24px);
    }
    
    img {
      max-width: 100%;
      height: auto;
      display: block;
    }
  </style>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel" data-type="module">
    const { useState, useEffect } = React;
    
    // External Link Icon Component
    function ExternalLinkIcon() {
      return (
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="18"
          height="18"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          strokeWidth="2"
          strokeLinecap="round"
          strokeLinejoin="round"
        >
          <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
          <polyline points="15 3 21 3 21 9"></polyline>
          <line x1="10" y1="14" x2="21" y2="3"></line>
        </svg>
      );
    }

    function ProjectsSection() {
      return (
        <section id="projects" className="py-20 px-4 sm:px-6 lg:px-8">
          <div className="max-w-7xl mx-auto">
            {/* Header */}
            <div className="text-center mb-16 animate-fade-in">
              <h2 className="text-3xl sm:text-4xl lg:text-5xl font-bold text-[#1E293B] mb-4">
                Featured Projects
              </h2>
              <div className="w-20 h-1 bg-[#2563EB] mx-auto rounded-full"></div>
            </div>

            <div className="space-y-12">
              {/* InkNest Project */}
              <div className="group animate-slide-up">
                <div className="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                  {/* Image */}
                  <div className="relative transform transition-transform duration-300 hover:scale-105">
                    <div className="relative rounded-2xl overflow-hidden shadow-2xl">
                      <img
                        src="https://images.unsplash.com/photo-1570913901232-e440173c0eaf?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxtb2JpbGUlMjBhcHAlMjBwb2V0cnklMjB3cml0aW5nJTIwaW50ZXJmYWNlfGVufDF8fHx8MTc3MjIwOTM0NHww&ixlib=rb-4.1.0&q=80&w=1080"
                        alt="InkNest"
                        className="w-full h-auto"
                      />
                      <div className="absolute inset-0 bg-gradient-to-t from-[#2563EB]/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
                      
                      {/* Overlay on Hover */}
                      <div className="absolute inset-0 flex items-center justify-center">
                        <button className="opacity-0 group-hover:opacity-100 transition-all duration-300 bg-white text-[#2563EB] px-6 py-3 rounded-lg shadow-lg flex items-center gap-2 transform hover:scale-110">
                          View Case Study
                          <ExternalLinkIcon />
                        </button>
                      </div>
                    </div>

                    {/* Floating Badge */}
                    <div className="absolute -bottom-4 -right-4 bg-[#2563EB] text-white px-4 py-2 rounded-xl shadow-lg animate-scale-in">
                      <span className="text-sm font-semibold">Figma</span>
                    </div>
                  </div>

                  {/* Content */}
                  <div className="space-y-6">
                    <div className="animate-slide-left">
                      <h3 className="text-3xl sm:text-4xl font-bold text-[#1E293B] mb-2">
                        InkNest
                      </h3>
                      <p className="text-xl text-[#2563EB] font-medium mb-6">Native language poetry app</p>
                    </div>

                    {/* Problem */}
                    <div className="bg-white/60 backdrop-blur-xl rounded-2xl p-6 shadow-lg border border-gray-100 animate-slide-left">
                      <h4 className="text-lg font-semibold text-[#2563EB] mb-3 flex items-center gap-2">
                        <span className="w-2 h-2 bg-[#2563EB] rounded-full"></span>
                        Problem
                      </h4>
                      <p className="text-gray-700">
                        Aspiring writers lack a dedicated platform to confidently create and share poetry in their native language with community support and growth opportunities.
                      </p>
                    </div>

                    {/* Solution */}
                    <div className="bg-white/60 backdrop-blur-xl rounded-2xl p-6 shadow-lg border border-gray-100 animate-slide-left">
                      <h4 className="text-lg font-semibold text-green-600 mb-3 flex items-center gap-2">
                        <span className="w-2 h-2 bg-green-600 rounded-full"></span>
                        Solution
                      </h4>
                      <p className="text-gray-700">
                        A mobile platform that enables writers to create, share, and improve native language poetry through intuitive tools, community engagement, competitions, and mentorship
                      </p>
                    </div>

                    {/* CTA Button - InkNest */}
                    <div className="animate-slide-left">
                      <a
                        href="https://www.behance.net/gallery/244861901/Native-language-poetry-app-%28InkNext%29"
                        target="_blank"
                        rel="noopener noreferrer"
                        className="inline-flex items-center gap-2 text-[#2563EB] hover:underline font-semibold transition-all hover:translate-x-1"
                      >
                        Learn More →
                        <ExternalLinkIcon />
                      </a>
                    </div>
                  </div>
                </div>
              </div>

              {/* Button Interaction Study Project */}
              <div className="group animate-slide-up" style={{animationDelay: '0.2s'}}>
                <div className="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
                  {/* Image */}
                  <div className="relative transform transition-transform duration-300 hover:scale-105 lg:order-2">
                    <div className="relative rounded-2xl overflow-hidden shadow-2xl">
                      <img
                        src="https://images.unsplash.com/photo-1764601841480-d3c8b8ee9918?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3w3Nzg4Nzd8MHwxfHNlYXJjaHwxfHxidXR0b24lMjBpbnRlcmZhY2UlMjBkZXNpZ24lMjBtb2Rlcm58ZW58MXx8fHwxNzcyMjA5MzQ0fDA&ixlib=rb-4.1.0&q=80&w=1080"
                        alt="Button Interaction Study"
                        className="w-full h-auto"
                      />
                      <div className="absolute inset-0 bg-gradient-to-t from-[#2563EB]/40 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"></div>
                      
                      {/* Overlay on Hover */}
                      <div className="absolute inset-0 flex items-center justify-center">
                        <button className="opacity-0 group-hover:opacity-100 transition-all duration-300 bg-white text-[#2563EB] px-6 py-3 rounded-lg shadow-lg flex items-center gap-2 transform hover:scale-110">
                          View Case Study
                          <ExternalLinkIcon />
                        </button>
                      </div>
                    </div>

                    {/* Floating Badge */}
                    <div className="absolute -bottom-4 -right-4 bg-[#2563EB] text-white px-4 py-2 rounded-xl shadow-lg animate-scale-in">
                      <span className="text-sm font-semibold">Figma</span>
                    </div>
                  </div>

                  {/* Content */}
                  <div className="space-y-6 lg:order-1">
                    <div className="animate-slide-right">
                      <h3 className="text-3xl sm:text-4xl font-bold text-[#1E293B] mb-2">
                        Button Interaction Study
                      </h3>
                      <p className="text-xl text-[#2563EB] font-medium mb-6">Micro Interaction System</p>
                    </div>

                    {/* Problem */}
                    <div className="bg-white/60 backdrop-blur-xl rounded-2xl p-6 shadow-lg border border-gray-100 animate-slide-right">
                      <h4 className="text-lg font-semibold text-[#2563EB] mb-3 flex items-center gap-2">
                        <span className="w-2 h-2 bg-[#2563EB] rounded-full"></span>
                        Problem
                      </h4>
                      <p className="text-gray-700">
                        Many interface buttons lack clear visual feedback, making it difficult for users to understand system status during interactions.
                      </p>
                    </div>

                    {/* Solution */}
                    <div className="bg-white/60 backdrop-blur-xl rounded-2xl p-6 shadow-lg border border-gray-100 animate-slide-right">
                      <h4 className="text-lg font-semibold text-green-600 mb-3 flex items-center gap-2">
                        <span className="w-2 h-2 bg-green-600 rounded-full"></span>
                        Solution
                      </h4>
                      <p className="text-gray-700">
                        Designed a responsive button interaction system with clear visual states and motion feedback to communicate user actions and system status effectively.
                      </p>
                    </div>

                    {/* CTA Button - Button Interaction Study */}
                    <div className="animate-slide-right">
                      <a
                        href="https://www.behance.net/gallery/244785579/Button-Interaction-Study"
                        target="_blank"
                        rel="noopener noreferrer"
                        className="inline-flex items-center gap-2 text-[#2563EB] hover:underline font-semibold transition-all hover:translate-x-1"
                      >
                        Learn More →
                        <ExternalLinkIcon />
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>
      );
    }

    // Render the app
    const root = ReactDOM.createRoot(document.getElementById('root'));
    root.render(<ProjectsSection />);
  </script>
  
  <!-- Babel Standalone for JSX -->
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  
  <style>
    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    
    @keyframes slideUp {
      from {
        opacity: 0;
        transform: translateY(40px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    
    @keyframes slideLeft {
      from {
        opacity: 0;
        transform: translateX(-30px);
      }
      to {
        opacity: 1;
        transform: translateX(0);
      }
    }
    
    @keyframes slideRight {
      from {
        opacity: 0;
        transform: translateX(30px);
      }
      to {
        opacity: 1;
        transform: translateX(0);
      }
    }
    
    @keyframes scaleIn {
      from {
        opacity: 0;
        transform: scale(0);
      }
      to {
        opacity: 1;
        transform: scale(1);
      }
    }
    
    .animate-fade-in {
      animation: fadeIn 0.6s ease-out;
    }
    
    .animate-slide-up {
      animation: slideUp 0.6s ease-out;
    }
    
    .animate-slide-left {
      animation: slideLeft 0.6s ease-out;
    }
    
    .animate-slide-right {
      animation: slideRight 0.6s ease-out;
    }
    
    .animate-scale-in {
      animation: scaleIn 0.4s ease-out 0.4s both;
    }
  </style>
</body>
</html>

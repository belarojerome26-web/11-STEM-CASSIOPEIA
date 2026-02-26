<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Café Reviews | Before the Coffee Gets Cold</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,400&family=Inter:wght@300;400;500;600&family=Noto+Serif+JP:wght@300;400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        'serif': ['Cormorant Garamond', 'serif'],
                        'sans': ['Inter', 'sans-serif'],
                        'jp': ['Noto Serif JP', 'serif'],
                    },
                    colors: {
                        'coffee': {
                            50: '#fdf8f6',
                            100: '#f2e8e5',
                            200: '#eaddd7',
                            300: '#e0cec7',
                            400: '#d2bab0',
                            500: '#a07e6f',
                            600: '#816456',
                            700: '#6b5347',
                            800: '#5a453b',
                            900: '#4a3a32',
                            950: '#2a211d',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #1a1512;
            color: #f5f5f0;
        }
        .glass-panel {
            background: rgba(42, 33, 29, 0.6);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(160, 126, 111, 0.2);
        }
        .review-card {
            transition: all 0.3s ease;
        }
        .review-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
            border-color: rgba(160, 126, 111, 0.4);
        }
        .star-rating {
            color: #a07e6f;
        }
        .star-rating .active {
            color: #f2e8e5;
        }
        .tag-pill {
            transition: all 0.2s;
        }
        .tag-pill:hover {
            background: rgba(160, 126, 111, 0.3);
        }
        .steam-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
            opacity: 0.03;
            background-image: url("data:image/svg+xml,%3Csvg width='100' height='100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M50 100 Q30 50 50 0' stroke='%23d2bab0' fill='none' stroke-width='0.5'/%3E%3C/svg%3E");
        }
        .modal-enter {
            animation: modalEnter 0.3s ease-out;
        }
        @keyframes modalEnter {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }
        .like-btn.active {
            color: #eaddd7;
        }
        .truncate-3 {
            display: -webkit-box;
            -webkit-line-clamp: 3;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
        .empty-icon {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        .steam-particle {
            position: absolute;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
        }
    </style>
</head>
<body class="font-sans antialiased min-h-screen relative">
    <div class="steam-bg"></div>
    <div id="steam-container" class="fixed inset-0 pointer-events-none z-0"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 glass-panel border-b border-coffee-800/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center space-x-3">
                    <i class="fas fa-mug-hot text-coffee-400 text-xl"></i>
                    <span class="font-serif text-xl italic text-coffee-100">Funiculi Funicula Reviews</span>
                </div>
                <div class="flex items-center space-x-4">
                    <button onclick="openModal()" class="bg-coffee-600 hover:bg-coffee-500 text-white px-4 py-2 rounded-sm text-sm font-medium transition-colors flex items-center space-x-2">
                        <i class="fas fa-pen"></i>
                        <span>Write First Review</span>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="relative pt-24 pb-12 px-4 sm:px-6 lg:px-8 z-10">
        <div class="max-w-7xl mx-auto">
            <div class="grid md:grid-cols-3 gap-8 items-center">
                <div class="md:col-span-2 space-y-4">
                    <div class="text-coffee-400 text-sm tracking-widest uppercase font-medium">Community Reviews</div>
                    <h1 class="font-serif text-4xl md:text-5xl lg:text-6xl text-coffee-100 leading-tight">
                        Before the Coffee<br>
                        <span class="italic text-coffee-300">Gets Cold</span>
                    </h1>
                    <p class="text-coffee-300 text-lg max-w-2xl leading-relaxed">
                        A blank slate. A fresh cup. Be the first to share your journey through the café. What would you change if you could go back?
                    </p>
                    <div class="flex items-center space-x-6 pt-4">
                        <div class="text-center">
                            <div class="text-2xl font-serif text-coffee-100" id="total-reviews">0</div>
                            <div class="text-xs text-coffee-500 uppercase tracking-wider">Reviews</div>
                        </div>
                        <div class="w-px h-8 bg-coffee-700"></div>
                        <div class="text-center">
                            <div class="text-2xl font-serif text-coffee-100" id="avg-rating">—</div>
                            <div class="text-xs text-coffee-500 uppercase tracking-wider">Avg Rating</div>
                        </div>
                        <div class="w-px h-8 bg-coffee-700"></div>
                        <div class="flex items-center space-x-1 text-coffee-700">
                            <i class="far fa-star"></i>
                            <i class="far fa-star"></i>
                            <i class="far fa-star"></i>
                            <i class="far fa-star"></i>
                            <i class="far fa-star"></i>
                        </div>
                    </div>
                </div>
                <div class="hidden md:block">
                    <div class="glass-panel p-6 rounded-lg border border-coffee-700/50 opacity-50">
                        <div class="space-y-4">
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-coffee-500">5 Stars</span>
                                <div class="flex-1 mx-3 h-2 bg-coffee-800 rounded-full overflow-hidden">
                                    <div class="h-full bg-coffee-400 w-0"></div>
                                </div>
                                <span class="text-coffee-600 w-8 text-right">0</span>
                            </div>
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-coffee-500">4 Stars</span>
                                <div class="flex-1 mx-3 h-2 bg-coffee-800 rounded-full overflow-hidden">
                                    <div class="h-full bg-coffee-400 w-0"></div>
                                </div>
                                <span class="text-coffee-600 w-8 text-right">0</span>
                            </div>
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-coffee-500">3 Stars</span>
                                <div class="flex-1 mx-3 h-2 bg-coffee-800 rounded-full overflow-hidden">
                                    <div class="h-full bg-coffee-400 w-0"></div>
                                </div>
                                <span class="text-coffee-600 w-8 text-right">0</span>
                            </div>
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-coffee-500">2 Stars</span>
                                <div class="flex-1 mx-3 h-2 bg-coffee-800 rounded-full overflow-hidden">
                                    <div class="h-full bg-coffee-400 w-0"></div>
                                </div>
                                <span class="text-coffee-600 w-8 text-right">0</span>
                            </div>
                            <div class="flex justify-between items-center text-sm">
                                <span class="text-coffee-500">1 Star</span>
                                <div class="flex-1 mx-3 h-2 bg-coffee-800 rounded-full overflow-hidden">
                                    <div class="h-full bg-coffee-400 w-0"></div>
                                </div>
                                <span class="text-coffee-600 w-8 text-right">0</span>
                            </div>
                        </div>
                        <div class="mt-4 text-center text-coffee-600 text-xs italic">
                            Waiting for first review...
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Filters (Disabled State) -->
    <section class="sticky top-16 z-40 glass-panel border-b border-coffee-800/30 py-4 px-4 sm:px-6 lg:px-8 opacity-50">
        <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-4">
            <div class="flex items-center space-x-2 overflow-x-auto pb-2 sm:pb-0">
                <button class="px-4 py-1.5 rounded-full text-sm border border-coffee-600 bg-coffee-600 text-white" disabled>
                    All Reviews
                </button>
                <button class="px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-600" disabled>
                    5 Stars
                </button>
                <button class="px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-600" disabled>
                    4 Stars
                </button>
                <button class="px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-600" disabled>
                    Character Analysis
                </button>
            </div>
            <div class="flex items-center space-x-2">
                <select disabled class="bg-coffee-900 border border-coffee-700 text-coffee-600 text-sm rounded-sm px-3 py-1.5">
                    <option>Newest First</option>
                </select>
            </div>
        </div>
    </section>

    <!-- Empty State -->
    <main class="relative z-10 px-4 sm:px-6 lg:px-8 py-24">
        <div class="max-w-4xl mx-auto text-center">
            <div class="empty-icon mb-8">
                <i class="fas fa-mug-hot text-8xl text-coffee-800"></i>
            </div>
            <h2 class="font-serif text-3xl md:text-4xl text-coffee-200 mb-4">
                The Café is Empty
            </h2>
            <p class="text-coffee-400 text-lg mb-8 max-w-xl mx-auto leading-relaxed">
                No one has taken the time-traveling seat yet. No stories have been shared. 
                The coffee is brewing, the ghost is waiting, and the chair is vacant.
            </p>
            <div class="space-y-4">
                <button onclick="openModal()" class="bg-coffee-600 hover:bg-coffee-500 text-white px-8 py-3 rounded-sm text-lg font-medium transition-colors inline-flex items-center space-x-2">
                    <i class="fas fa-pen"></i>
                    <span>Write the First Review</span>
                </button>
                <p class="text-coffee-600 text-sm">
                    Share your thoughts on Toshikazu Kawaguchi's novel
                </p>
            </div>
            
            <div class="mt-16 grid md:grid-cols-3 gap-6 text-left max-w-3xl mx-auto">
                <div class="glass-panel p-4 rounded-sm border border-coffee-800/30">
                    <div class="text-coffee-500 text-xs uppercase tracking-widest mb-2">Step 1</div>
                    <div class="text-coffee-300 text-sm">Rate the book and choose your favorite character's story</div>
                </div>
                <div class="glass-panel p-4 rounded-sm border border-coffee-800/30">
                    <div class="text-coffee-500 text-xs uppercase tracking-widest mb-2">Step 2</div>
                    <div class="text-coffee-300 text-sm">Write about what resonated with you—the themes, the emotions, the rules</div>
                </div>
                <div class="glass-panel p-4 rounded-sm border border-coffee-800/30">
                    <div class="text-coffee-500 text-xs uppercase tracking-widest mb-2">Step 3</div>
                    <div class="text-coffee-300 text-sm">Tag your review to help others find perspectives like yours</div>
                </div>
            </div>
        </div>
    </main>

    <!-- Write Review Modal -->
    <div id="review-modal" class="fixed inset-0 z-50 hidden">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" onclick="closeModal()"></div>
        <div class="relative min-h-screen flex items-center justify-center p-4">
            <div class="glass-panel w-full max-w-2xl rounded-lg border border-coffee-600/50 modal-enter max-h-[90vh] overflow-y-auto">
                <div class="sticky top-0 glass-panel border-b border-coffee-700/50 p-6 flex justify-between items-center">
                    <h2 class="font-serif text-2xl text-coffee-100">Write Your Review</h2>
                    <button onclick="closeModal()" class="text-coffee-400 hover:text-white transition-colors">
                        <i class="fas fa-times text-xl"></i>
                    </button>
                </div>
                
                <form id="review-form" class="p-6 space-y-6" onsubmit="submitReview(event)">
                    <!-- Rating -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Your Rating <span class="text-red-400">*</span></label>
                        <div class="flex items-center space-x-2" id="star-input">
                            <button type="button" onclick="setRating(1)" class="star-btn text-2xl text-coffee-700 hover:text-coffee-300 transition-colors"><i class="fas fa-star"></i></button>
                            <button type="button" onclick="setRating(2)" class="star-btn text-2xl text-coffee-700 hover:text-coffee-300 transition-colors"><i class="fas fa-star"></i></button>
                            <button type="button" onclick="setRating(3)" class="star-btn text-2xl text-coffee-700 hover:text-coffee-300 transition-colors"><i class="fas fa-star"></i></button>
                            <button type="button" onclick="setRating(4)" class="star-btn text-2xl text-coffee-700 hover:text-coffee-300 transition-colors"><i class="fas fa-star"></i></button>
                            <button type="button" onclick="setRating(5)" class="star-btn text-2xl text-coffee-700 hover:text-coffee-300 transition-colors"><i class="fas fa-star"></i></button>
                        </div>
                        <input type="hidden" id="rating-value" required>
                        <p class="text-red-400 text-sm mt-1 hidden" id="rating-error">Please select a rating</p>
                    </div>

                    <!-- Name -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Your Name <span class="text-red-400">*</span></label>
                        <input type="text" id="reviewer-name" required
                            class="w-full bg-coffee-900/50 border border-coffee-700 rounded-sm px-4 py-2 text-coffee-100 placeholder-coffee-600 focus:outline-none focus:border-coffee-500 transition-colors"
                            placeholder="How should we address you?">
                    </div>

                    <!-- Title -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Review Title <span class="text-red-400">*</span></label>
                        <input type="text" id="review-title" required
                            class="w-full bg-coffee-900/50 border border-coffee-700 rounded-sm px-4 py-2 text-coffee-100 placeholder-coffee-600 focus:outline-none focus:border-coffee-500 transition-colors"
                            placeholder="Sum up your experience in a few words">
                    </div>

                    <!-- Content -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Your Review <span class="text-red-400">*</span></label>
                        <textarea id="review-content" required rows="5"
                            class="w-full bg-coffee-900/50 border border-coffee-700 rounded-sm px-4 py-2 text-coffee-100 placeholder-coffee-600 focus:outline-none focus:border-coffee-500 transition-colors resize-none"
                            placeholder="What did you think about the book? Which character's story resonated with you? Would you sit in the time-traveling chair?"></textarea>
                        <div class="flex justify-between text-xs text-coffee-500 mt-1">
                            <span>Min. 50 characters</span>
                            <span id="char-count">0 characters</span>
                        </div>
                    </div>

                    <!-- Tags -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Tags (select all that apply)</label>
                        <div class="flex flex-wrap gap-2">
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="emotional">Emotional</button>
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="character">Character Analysis</button>
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="philosophical">Philosophical</button>
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="spoilers">Contains Spoilers</button>
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="reread">Worth Re-reading</button>
                            <button type="button" onclick="toggleTag(this)" class="tag-btn px-3 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 hover:border-coffee-500 transition-all" data-tag="recommend">Highly Recommend</button>
                        </div>
                        <input type="hidden" id="selected-tags">
                    </div>

                    <!-- Favorite Character -->
                    <div>
                        <label class="block text-sm font-medium text-coffee-300 mb-2">Favorite Character/Story</label>
                        <select id="favorite-character" class="w-full bg-coffee-900/50 border border-coffee-700 rounded-sm px-4 py-2 text-coffee-100 focus:outline-none focus:border-coffee-500">
                            <option value="">Select a character...</option>
                            <option value="fumiko">Fumiko (The Lovers)</option>
                            <option value="kohtake">Kohtake (Husband and Wife)</option>
                            <option value="hirai">Hirai (The Sisters)</option>
                            <option value="kei">Kei (Mother and Child)</option>
                            <option value="kazu">Kazu (The Waitress)</option>
                            <option value="ghost">The Ghost</option>
                            <option value="all">Loved them all</option>
                        </select>
                    </div>

                    <div class="pt-4 border-t border-coffee-700/50 flex justify-end space-x-3">
                        <button type="button" onclick="closeModal()" class="px-6 py-2 rounded-sm border border-coffee-600 text-coffee-300 hover:bg-coffee-800 transition-colors">
                            Cancel
                        </button>
                        <button type="submit" class="px-6 py-2 rounded-sm bg-coffee-600 text-white hover:bg-coffee-500 transition-colors font-medium">
                            Publish Review
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- Reviews Grid (Hidden Initially) -->
    <main id="reviews-container" class="relative z-10 px-4 sm:px-6 lg:px-8 py-8 pb-24 hidden">
        <div class="max-w-7xl mx-auto">
            <!-- Filters -->
            <section class="glass-panel border border-coffee-800/30 rounded-lg p-4 mb-6">
                <div class="flex flex-wrap items-center justify-between gap-4">
                    <div class="flex items-center space-x-2 overflow-x-auto pb-2 sm:pb-0">
                        <button onclick="filterReviews('all')" class="filter-btn active px-4 py-1.5 rounded-full text-sm border border-coffee-600 bg-coffee-600 text-white transition-all" data-filter="all">
                            All Reviews
                        </button>
                        <button onclick="filterReviews('5')" class="filter-btn px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-300 hover:border-coffee-500 transition-all" data-filter="5">
                            5 Stars
                        </button>
                        <button onclick="filterReviews('4')" class="filter-btn px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-300 hover:border-coffee-500 transition-all" data-filter="4">
                            4 Stars
                        </button>
                        <button onclick="filterReviews('3')" class="filter-btn px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-300 hover:border-coffee-500 transition-all" data-filter="3">
                            3 Stars
                        </button>
                        <button onclick="filterReviews('character')" class="filter-btn px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-300 hover:border-coffee-500 transition-all" data-filter="character">
                            Character Analysis
                        </button>
                        <button onclick="filterReviews('emotional')" class="filter-btn px-4 py-1.5 rounded-full text-sm border border-coffee-700 text-coffee-300 hover:border-coffee-500 transition-all" data-filter="emotional">
                            Emotional Impact
                        </button>
                    </div>
                    <div class="flex items-center space-x-2">
                        <select id="sort-select" onchange="sortReviews()" class="bg-coffee-900 border border-coffee-700 text-coffee-200 text-sm rounded-sm px-3 py-1.5 focus:outline-none focus:border-coffee-500">
                            <option value="newest">Newest First</option>
                            <option value="oldest">Oldest First</option>
                            <option value="highest">Highest Rated</option>
                            <option value="lowest">Lowest Rated</option>
                            <option value="popular">Most Popular</option>
                        </select>
                    </div>
                </div>
            </section>

            <div id="reviews-grid" class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- Reviews injected by JS -->
            </div>
            <div id="empty-filter-state" class="hidden text-center py-20">
                <i class="fas fa-filter text-4xl text-coffee-700 mb-4"></i>
                <p class="text-coffee-400">No reviews match this filter.</p>
            </div>
        </div>
    </main>

    <!-- Detail Modal -->
    <div id="detail-modal" class="fixed inset-0 z-50 hidden">
        <div class="absolute inset-0 bg-black/80 backdrop-blur-sm" onclick="closeDetailModal()"></div>
        <div class="relative min-h-screen flex items-center justify-center p-4">
            <div class="glass-panel w-full max-w-3xl rounded-lg border border-coffee-600/50 modal-enter max-h-[90vh] overflow-y-auto">
                <div class="p-6 md:p-8" id="detail-content">
                    <!-- Content injected by JS -->
                </div>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="relative z-10 border-t border-coffee-800/30 py-8 px-4 sm:px-6 lg:px-8 mt-auto">
        <div class="max-w-7xl mx-auto text-center text-coffee-600 text-sm">
            <p class="font-serif italic text-coffee-500 mb-2">"The present won't change, but you will."</p>
            <p>Waiting for the first traveler to arrive.</p>
        </div>
    </footer>

    <script>
        // Empty Data Store
        let reviews = [];
        let currentFilter = 'all';
        let currentSort = 'newest';
        let selectedRating = 0;
        let selectedTags = [];

        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            updateStats();
            initSteam();
            
            // Character count
            document.getElementById('review-content').addEventListener('input', (e) => {
                document.getElementById('char-count').textContent = e.target.value.length + ' characters';
            });
        });

        // Steam Animation
        function initSteam() {
            const container = document.getElementById('steam-container');
            
            function createParticle() {
                const particle = document.createElement('div');
                particle.className = 'steam-particle';
                const size = Math.random() * 60 + 20;
                particle.style.width = size + 'px';
                particle.style.height = size + 'px';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.bottom = '0';
                particle.style.opacity = '0';
                
                container.appendChild(particle);
                
                let pos = 0;
                let opacity = 0;
                let drift = (Math.random() - 0.5) * 2;
                
                const animate = () => {
                    pos += 0.5;
                    opacity = pos < 50 ? pos / 100 : Math.max(0, (100 - pos) / 100);
                    
                    particle.style.bottom = pos + '%';
                    particle.style.opacity = opacity * 0.15;
                    particle.style.transform = `translateX(${drift * pos / 10}px)`;
                    
                    if (pos < 100) {
                        requestAnimationFrame(animate);
                    } else {
                        particle.remove();
                    }
                };
                
                requestAnimationFrame(animate);
            }
            
            setInterval(createParticle, 2000);
        }

        // Render Reviews
        function renderReviews() {
            const grid = document.getElementById('reviews-grid');
            const emptyFilter = document.getElementById('empty-filter-state');
            
            let filtered = reviews.filter(r => {
                if (currentFilter === 'all') return true;
                if (['5', '4', '3', '2', '1'].includes(currentFilter)) {
                    return r.rating === parseInt(currentFilter);
                }
                return r.tags.includes(currentFilter);
            });

            // Sort
            filtered.sort((a, b) => {
                switch(currentSort) {
                    case 'newest': return new Date(b.date) - new Date(a.date);
                    case 'oldest': return new Date(a.date) - new Date(b.date);
                    case 'highest': return b.rating - a.rating;
                    case 'lowest': return a.rating - b.rating;
                    case 'popular': return b.likes - a.likes;
                    default: return 0;
                }
            });

            if (filtered.length === 0 && reviews.length > 0) {
                grid.innerHTML = '';
                emptyFilter.classList.remove('hidden');
                return;
            }
            
            emptyFilter.classList.add('hidden');
            
            grid.innerHTML = filtered.map(review => `
                <article class="review-card glass-panel rounded-lg border border-coffee-800/50 overflow-hidden cursor-pointer" onclick="openDetail(${review.id})">
                    <div class="p-6">
                        <div class="flex justify-between items-start mb-4">
                            <div class="flex items-center space-x-3">
                                <div class="w-10 h-10 rounded-full bg-coffee-700 flex items-center justify-center text-coffee-200 font-serif text-sm">
                                    ${review.avatar}
                                </div>
                                <div>
                                    <div class="text-coffee-200 font-medium text-sm">${review.name}</div>
                                    <div class="text-coffee-500 text-xs">${formatDate(review.date)}</div>
                                </div>
                            </div>
                            <div class="flex items-center space-x-1 star-rating">
                                ${renderStars(review.rating)}
                            </div>
                        </div>
                        
                        <h3 class="font-serif text-xl text-coffee-100 mb-3 line-clamp-2">${review.title}</h3>
                        <p class="text-coffee-300 text-sm leading-relaxed mb-4 truncate-3">${review.content}</p>
                        
                        <div class="flex flex-wrap gap-2 mb-4">
                            ${review.tags.map(tag => `
                                <span class="tag-pill px-2 py-1 rounded-full text-xs border border-coffee-700 text-coffee-400 bg-coffee-900/30">
                                    ${tag}
                                </span>
                            `).join('')}
                        </div>
                        
                        <div class="flex items-center justify-between pt-4 border-t border-coffee-800/30">
                            <div class="flex items-center space-x-4 text-sm text-coffee-500">
                                <button onclick="event.stopPropagation(); likeReview(${review.id})" class="like-btn flex items-center space-x-1 hover:text-coffee-300 transition-colors ${review.liked ? 'active' : ''}">
                                    <i class="${review.liked ? 'fas' : 'far'} fa-heart"></i>
                                    <span>${review.likes}</span>
                                </button>
                            </div>
                            ${review.character ? `
                                <div class="text-xs text-coffee-500">
                                    Fav: <span class="text-coffee-400 capitalize">${getCharacterName(review.character)}</span>
                                </div>
                            ` : ''}
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function renderStars(rating) {
            return Array(5).fill(0).map((_, i) => `
                <i class="${i < rating ? 'fas' : 'far'} fa-star ${i < rating ? 'active' : ''}"></i>
            `).join('');
        }

        function formatDate(dateStr) {
            const date = new Date(dateStr);
            return date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
        }

        function getCharacterName(char) {
            const names = {
                'fumiko': 'Fumiko',
                'kohtake': 'Kohtake',
                'hirai': 'Hirai',
                'kei': 'Kei',
                'kazu': 'Kazu',
                'ghost': 'The Ghost',
                'all': 'All'
            };
            return names[char] || char;
        }

        // Stats
        function updateStats() {
            document.getElementById('total-reviews').textContent = reviews.length;
            
            if (reviews.length === 0) {
                document.getElementById('avg-rating').textContent = '—';
                return;
            }
            
            const avg = reviews.reduce((acc, r) => acc + r.rating, 0) / reviews.length;
            document.getElementById('avg-rating').textContent = avg.toFixed(1);
        }

        // Filter
        function filterReviews(filter) {
            currentFilter = filter;
            
            document.querySelectorAll('.filter-btn').forEach(btn => {
                if (btn.dataset.filter === filter) {
                    btn.classList.add('bg-coffee-600', 'text-white', 'border-coffee-600');
                    btn.classList.remove('text-coffee-300', 'border-coffee-700');
                } else {
                    btn.classList.remove('bg-coffee-600', 'text-white', 'border-coffee-600');
                    btn.classList.add('text-coffee-300', 'border-coffee-700');
                }
            });
            
            renderReviews();
        }

        // Sort
        function sortReviews() {
            currentSort = document.getElementById('sort-select').value;
            renderReviews();
        }

        // Like
        function likeReview(id) {
            const review = reviews.find(r => r.id === id);
            if (review) {
                if (!review.liked) {
                    review.likes++;
                    review.liked = true;
                } else {
                    review.likes--;
                    review.liked = false;
                }
                renderReviews();
            }
        }

        // Modal Controls
        function openModal() {
            document.getElementById('review-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeModal() {
            document.getElementById('review-modal').classList.add('hidden');
            document.body.style.overflow = '';
            resetForm();
        }

        function openDetail(id) {
            const review = reviews.find(r => r.id === id);
            if (!review) return;
            
            const content = document.getElementById('detail-content');
            content.innerHTML = `
                <div class="flex justify-between items-start mb-6">
                    <div class="flex items-center space-x-4">
                        <div class="w-14 h-14 rounded-full bg-coffee-700 flex items-center justify-center text-coffee-200 font-serif text-lg">
                            ${review.avatar}
                        </div>
                        <div>
                            <div class="text-coffee-200 font-medium text-lg">${review.name}</div>
                            <div class="text-coffee-500 text-sm">${formatDate(review.date)}</div>
                        </div>
                    </div>
                    <button onclick="closeDetailModal()" class="text-coffee-400 hover:text-white transition-colors">
                        <i class="fas fa-times text-xl"></i>
                    </button>
                </div>
                
                <div class="flex items-center space-x-1 star-rating text-lg mb-4">
                    ${renderStars(review.rating)}
                </div>
                
                <h2 class="font-serif text-3xl text-coffee-100 mb-6">${review.title}</h2>
                
                <div class="prose prose-invert max-w-none mb-6">
                    <p class="text-coffee-200 leading-relaxed whitespace-pre-line">${review.content}</p>
                </div>
                
                <div class="flex flex-wrap gap-2 mb-6">
                    ${review.tags.map(tag => `
                        <span class="px-3 py-1 rounded-full text-sm border border-coffee-600 text-coffee-300 bg-coffee-900/50">
                            ${tag}
                        </span>
                    `).join('')}
                </div>
                
                ${review.character ? `
                    <div class="flex items-center space-x-2 text-coffee-400 mb-6 p-4 bg-coffee-900/30 rounded-sm border-l-2 border-coffee-600">
                        <i class="fas fa-user text-coffee-500"></i>
                        <span class="text-sm">Favorite Character/Story: <span class="text-coffee-200 font-medium">${getCharacterName(review.character)}</span></span>
                    </div>
                ` : ''}
                
                <div class="flex items-center justify-between pt-6 border-t border-coffee-700/50">
                    <button onclick="likeReview(${review.id}); openDetail(${review.id})" class="like-btn flex items-center space-x-2 text-coffee-400 hover:text-coffee-200 transition-colors ${review.liked ? 'text-coffee-200' : ''}">
                        <i class="${review.liked ? 'fas' : 'far'} fa-heart text-xl"></i>
                        <span>${review.likes} people found this helpful</span>
                    </button>
                    <div class="text-coffee-500 text-sm">
                        Review #${review.id}
                    </div>
                </div>
            `;
            
            document.getElementById('detail-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeDetailModal() {
            document.getElementById('detail-modal').classList.add('hidden');
            document.body.style.overflow = '';
        }

        // Form Handling
        function setRating(rating) {
            selectedRating = rating;
            document.getElementById('rating-value').value = rating;
            
            const stars = document.querySelectorAll('.star-btn');
            stars.forEach((btn, index) => {
                if (index < rating) {
                    btn.classList.add('text-coffee-200');
                    btn.classList.remove('text-coffee-700');
                } else {
                    btn.classList.remove('text-coffee-200');
                    btn.classList.add('text-coffee-700');
                }
            });
            
            document.getElementById('rating-error').classList.add('hidden');
        }

        function toggleTag(btn) {
            const tag = btn.dataset.tag;
            
            if (selectedTags.includes(tag)) {
                selectedTags = selectedTags.filter(t => t !== tag);
                btn.classList.remove('bg-coffee-600', 'text-white', 'border-coffee-600');
                btn.classList.add('text-coffee-400', 'border-coffee-700');
            } else {
                selectedTags.push(tag);
                btn.classList.add('bg-coffee-600', 'text-white', 'border-coffee-600');
                btn.classList.remove('text-coffee-400', 'border-coffee-700');
            }
            
            document.getElementById('selected-tags').value = selectedTags.join(',');
        }

        function submitReview(e) {
            e.preventDefault();
            
            if (selectedRating === 0) {
                document.getElementById('rating-error').classList.remove('hidden');
                return;
            }
            
            const content = document.getElementById('review-content').value;
            if (content.length < 50) {
                alert('Please write at least 50 characters.');
                return;
            }
            
            const name = document.getElementById('reviewer-name').value;
            const title = document.getElementById('review-title').value;
            const character = document.getElementById('favorite-character').value;
            
            const newReview = {
                id: reviews.length + 1,
                name: name,
                title: title,
                content: content,
                rating: selectedRating,
                date: new Date().toISOString().split('T')[0],
                likes: 0,
                tags: [...selectedTags],
                character: character,
                avatar: name.split(' ').map(n => n[0]).join('').toUpperCase().slice(0, 2),
                comments: 0
            };
            
            reviews.unshift(newReview);
            
            closeModal();
            
            // Switch to reviews view if first review
            if (reviews.length === 1) {
                document.getElementById('reviews-container').classList.remove('hidden');
                document.querySelector('main:not(#reviews-container)').classList.add('hidden');
                document.querySelector('nav button span').textContent = 'Write Review';
            }
            
            renderReviews();
            updateStats();
            
            // Scroll to reviews
            document.getElementById('reviews-container').scrollIntoView({ behavior: 'smooth' });
        }

        function resetForm() {
            document.getElementById('review-form').reset();
            selectedRating = 0;
            selectedTags = [];
            document.querySelectorAll('.star-btn').forEach(btn => {
                btn.classList.remove('text-coffee-200');
                btn.classList.add('text-coffee-700');
            });
            document.querySelectorAll('.tag-btn').forEach(btn => {
                btn.classList.remove('bg-coffee-600', 'text-white', 'border-coffee-600');
                btn.classList.add('text-coffee-400', 'border-coffee-700');
            });
            document.getElementById('char-count').textContent = '0 characters';
        }

        // Close modals on escape key
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                closeModal();
                closeDetailModal();
            }
        });
    </script>
</body>
</html>

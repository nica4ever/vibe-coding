<script>
  import { onMount } from 'svelte';
  
  let windowWidth = 1200;
  let selectedCategory = 0;
  let selectedTab = 0;
  let tabPage = 0;
  
  // Hover menu control
  let hoveredCategory = null;
  let clickedCategory = null;
  let menuTimeout = null;
  let isOverMenu = false;
  let isOverSubmenu = false;

  // Banner slider
  let currentBanner = 0;
  let bannerTransition = true;
  const banners = [
    { id: 1, gradient: 'from-blue-500 via-blue-600 to-purple-600', title: 'Special Offers', subtitle: 'Discover amazing deals on top products' },
    { id: 2, gradient: 'from-orange-500 via-red-500 to-pink-500', title: 'Summer Sale', subtitle: 'Up to 50% off on selected items' },
    { id: 3, gradient: 'from-green-500 via-teal-500 to-cyan-500', title: 'New Arrivals', subtitle: 'Check out the latest products' },
    { id: 4, gradient: 'from-purple-500 via-pink-500 to-rose-500', title: 'Flash Deals', subtitle: 'Limited time offers - act fast!' },
    { id: 5, gradient: 'from-indigo-500 via-blue-500 to-cyan-500', title: 'Member Exclusive', subtitle: 'Special prices for members only' },
  ];
  
  // Animation control
  let animateProducts = Array(16).fill(false);
  let animateDirection = Array(16).fill('right');
  let animateTabs = false;
  let tabDirection = 'right';
  
  onMount(() => {
    windowWidth = window.innerWidth;
  });

  $: buttonsInside = windowWidth < 1440;
  $: isMobile = windowWidth < 640;
  
  function getBaseItemsPerPage(width) {
    if (width < 480) return 2;
    if (width < 640) return 3;
    if (width < 900) return 4;
    return 5;
  }
  
  function getBaseCategoryItemsPerPage(width) {
    if (width < 480) return 3;
    if (width < 640) return 5;
    if (width < 900) return 7;
    return 10;
  }

  function getBaseTabsPerPage(width) {
    if (width < 400) return 2;
    if (width < 550) return 3;
    if (width < 750) return 4;
    return 6;
  }
  
  function findEvenItemsPerPage(calculated, totalItems, minItems, maxItems) {
    const divisors = [];
    for (let i = minItems; i <= maxItems; i++) {
      if (totalItems % i === 0) {
        divisors.push(i);
      }
    }
    
    if (divisors.length === 0) {
      return calculated;
    }
    
    let closest = divisors[0];
    let minDiff = Math.abs(calculated - closest);
    
    for (const d of divisors) {
      const diff = Math.abs(calculated - d);
      if (diff < minDiff || (diff === minDiff && d > closest)) {
        minDiff = diff;
        closest = d;
      }
    }
    
    return closest;
  }
  
  const totalProducts = 20;
  $: baseItemsPerPage = getBaseItemsPerPage(windowWidth);
  $: itemsPerPage = findEvenItemsPerPage(baseItemsPerPage, totalProducts, 2, 5);
  
  const totalCategories = 30;
  $: baseCategoryItemsPerPage = getBaseCategoryItemsPerPage(windowWidth);
  $: categoryItemsPerPage = findEvenItemsPerPage(baseCategoryItemsPerPage, totalCategories, 3, 10);

  const categories = {
    title: "Categories",
    items: Array(totalCategories).fill(null).map((_, i) => ({ id: i + 1 }))
  };
  let categoryPage = 0;
  $: categoryTotalPages = Math.ceil(categories.items.length / categoryItemsPerPage);
  $: if (categoryPage >= categoryTotalPages) categoryPage = Math.max(0, categoryTotalPages - 1);
  
  function nextCategory() {
    if (categoryPage < categoryTotalPages - 1) {
      categoryPage++;
    }
  }
  function prevCategory() {
    if (categoryPage > 0) {
      categoryPage--;
    }
  }

  const rows = Array(16).fill(null).map((_, rowIndex) => ({
    title: `Featured Products ${rowIndex + 1}`,
    products: Array(totalProducts).fill(null).map((_, i) => ({ id: i + 1 }))
  }));
  
  let currentPages = Array(16).fill(0);
  
  $: rowTotalPages = rows.map(row => Math.ceil(row.products.length / itemsPerPage));
  
  $: rowVisibleProducts = rows.map((row, i) => {
    const page = currentPages[i];
    return row.products.slice(page * itemsPerPage, (page + 1) * itemsPerPage);
  });
  
  $: {
    if (itemsPerPage) {
      let needsUpdate = false;
      const newPages = currentPages.map((page, i) => {
        const maxPage = rowTotalPages[i] - 1;
        if (page > maxPage) {
          needsUpdate = true;
          return Math.max(0, maxPage);
        }
        return page;
      });
      if (needsUpdate) {
        currentPages = newPages;
      }
    }
  }
  
  function nextPage(rowIndex) {
    if (currentPages[rowIndex] < rowTotalPages[rowIndex] - 1) {
      animateDirection[rowIndex] = 'right';
      animateProducts[rowIndex] = true;
      currentPages[rowIndex]++;
      currentPages = currentPages;
    }
  }
  
  function prevPage(rowIndex) {
    if (currentPages[rowIndex] > 0) {
      animateDirection[rowIndex] = 'left';
      animateProducts[rowIndex] = true;
      currentPages[rowIndex]--;
      currentPages = currentPages;
    }
  }
  
  function setPage(rowIndex, page) {
    animateDirection[rowIndex] = 'down';
    animateProducts[rowIndex] = true;
    currentPages[rowIndex] = page;
    currentPages = currentPages;
  }

  function getAnimationClass(rowIndex) {
    if (!animateProducts[rowIndex]) return '';
    switch (animateDirection[rowIndex]) {
      case 'left': return 'animate-slideInLeft';
      case 'down': return 'animate-slideInDown';
      default: return 'animate-slideInRight';
    }
  }

  function getAnimationDelay(rowIndex, i) {
    if (!animateProducts[rowIndex]) return '';
    if (animateDirection[rowIndex] === 'left') {
      const count = rowVisibleProducts[rowIndex].length;
      return `animation-delay: ${(count - 1 - i) * 50}ms`;
    }
    return `animation-delay: ${i * 50}ms`;
  }

  function getTabAnimationClass() {
    if (!animateTabs) return '';
    return tabDirection === 'left' ? 'animate-slideInLeft' : 'animate-slideInRight';
  }

  function getTabAnimationDelay(i) {
    if (!animateTabs) return '';
    if (tabDirection === 'left') {
      const count = visibleTabs.length;
      return `animation-delay: ${(count - 1 - i) * 50}ms`;
    }
    return `animation-delay: ${i * 50}ms`;
  }

  // Menu categories with subcategories
  const menuCategories = [
    { 
      icon: "💻", 
      label: "Laptops & Phones",
      slug: "laptops-phones",
      subcategories: [
        { name: "Laptops", items: ["Gaming Laptops", "Business Laptops", "Ultrabooks", "Chromebooks"] },
        { name: "Phones", items: ["Smartphones", "Feature Phones", "Refurbished", "Accessories"] },
        { name: "Tablets", items: ["iPad", "Android Tablets", "Windows Tablets", "E-Readers"] },
        { name: "Accessories", items: ["Cases", "Chargers", "Screen Protectors", "Cables"] }
      ]
    },
    { 
      icon: "🖥️", 
      label: "PC & Software",
      slug: "pc-software",
      subcategories: [
        { name: "Computers", items: ["Desktop PCs", "All-in-One", "Mini PCs", "Workstations"] },
        { name: "Components", items: ["Processors", "Graphics Cards", "RAM", "Storage"] },
        { name: "Peripherals", items: ["Monitors", "Keyboards", "Mice", "Webcams"] },
        { name: "Software", items: ["Operating Systems", "Office", "Antivirus", "Creative"] }
      ]
    },
    { 
      icon: "📺", 
      label: "TV & Audio",
      slug: "tv-audio",
      subcategories: [
        { name: "Televisions", items: ["OLED TVs", "QLED TVs", "Smart TVs", "4K TVs"] },
        { name: "Audio", items: ["Soundbars", "Home Theater", "Speakers", "Headphones"] },
        { name: "Streaming", items: ["Media Players", "Projectors", "Screens", "Mounts"] },
        { name: "Accessories", items: ["Remote Controls", "Cables", "Wall Mounts", "Stands"] }
      ]
    },
    { 
      icon: "🏠", 
      label: "Home Appliances",
      slug: "home-appliances",
      subcategories: [
        { name: "Kitchen", items: ["Refrigerators", "Ovens", "Microwaves", "Dishwashers"] },
        { name: "Laundry", items: ["Washing Machines", "Dryers", "Irons", "Steamers"] },
        { name: "Climate", items: ["Air Conditioners", "Heaters", "Fans", "Purifiers"] },
        { name: "Cleaning", items: ["Vacuums", "Robot Cleaners", "Steam Mops", "Pressure Washers"] }
      ]
    },
    { 
      icon: "🎮", 
      label: "Gaming",
      slug: "gaming",
      subcategories: [
        { name: "Consoles", items: ["PlayStation", "Xbox", "Nintendo", "Retro"] },
        { name: "PC Gaming", items: ["Gaming PCs", "Gaming Laptops", "VR Headsets", "Streaming"] },
        { name: "Accessories", items: ["Controllers", "Headsets", "Gaming Chairs", "Desks"] },
        { name: "Games", items: ["PS5 Games", "Xbox Games", "Switch Games", "PC Games"] }
      ]
    },
    { 
      icon: "🛒", 
      label: "Groceries",
      slug: "groceries",
      subcategories: [
        { name: "Food", items: ["Fresh Produce", "Dairy", "Meat & Fish", "Bakery"] },
        { name: "Beverages", items: ["Water", "Soft Drinks", "Coffee & Tea", "Juices"] },
        { name: "Pantry", items: ["Canned Goods", "Pasta & Rice", "Snacks", "Condiments"] },
        { name: "Household", items: ["Cleaning Supplies", "Paper Products", "Laundry", "Storage"] }
      ]
    },
    { 
      icon: "👕", 
      label: "Fashion",
      slug: "fashion",
      subcategories: [
        { name: "Men", items: ["T-Shirts", "Shirts", "Pants", "Suits"] },
        { name: "Women", items: ["Dresses", "Tops", "Skirts", "Jackets"] },
        { name: "Kids", items: ["Boys Clothing", "Girls Clothing", "Baby", "School Uniforms"] },
        { name: "Accessories", items: ["Bags", "Watches", "Jewelry", "Sunglasses"] }
      ]
    },
    { 
      icon: "💄", 
      label: "Beauty & Care",
      slug: "beauty-care",
      subcategories: [
        { name: "Skincare", items: ["Cleansers", "Moisturizers", "Serums", "Sunscreen"] },
        { name: "Makeup", items: ["Foundation", "Lipstick", "Eye Makeup", "Brushes"] },
        { name: "Hair Care", items: ["Shampoo", "Conditioner", "Styling", "Tools"] },
        { name: "Personal Care", items: ["Oral Care", "Body Care", "Fragrances", "Men's Grooming"] }
      ]
    },
    { 
      icon: "🔧", 
      label: "Tools & DIY",
      slug: "tools-diy",
      subcategories: [
        { name: "Power Tools", items: ["Drills", "Saws", "Sanders", "Grinders"] },
        { name: "Hand Tools", items: ["Screwdrivers", "Wrenches", "Pliers", "Hammers"] },
        { name: "Garden", items: ["Lawn Mowers", "Trimmers", "Pressure Washers", "Tools"] },
        { name: "Safety", items: ["Gloves", "Glasses", "Masks", "First Aid"] }
      ]
    },
    { 
      icon: "⚽", 
      label: "Sports & Fitness",
      slug: "sports-fitness",
      subcategories: [
        { name: "Exercise", items: ["Treadmills", "Exercise Bikes", "Weights", "Yoga"] },
        { name: "Team Sports", items: ["Football", "Basketball", "Tennis", "Golf"] },
        { name: "Outdoor", items: ["Camping", "Hiking", "Cycling", "Water Sports"] },
        { name: "Sportswear", items: ["Shoes", "Clothing", "Accessories", "Bags"] }
      ]
    },
    { 
      icon: "🚗", 
      label: "Auto & Moto",
      slug: "auto-moto",
      subcategories: [
        { name: "Car Parts", items: ["Engine", "Brakes", "Suspension", "Electrical"] },
        { name: "Accessories", items: ["Car Care", "Interior", "Exterior", "Electronics"] },
        { name: "Motorcycle", items: ["Parts", "Helmets", "Gear", "Accessories"] },
        { name: "Tools", items: ["Diagnostic", "Repair", "Maintenance", "Emergency"] }
      ]
    },
    { 
      icon: "🧸", 
      label: "Toys & Kids",
      slug: "toys-kids",
      subcategories: [
        { name: "Toys", items: ["Action Figures", "Dolls", "Building Sets", "Puzzles"] },
        { name: "Baby", items: ["Strollers", "Car Seats", "Feeding", "Nursery"] },
        { name: "Learning", items: ["Educational Toys", "Books", "Art Supplies", "STEM"] },
        { name: "Outdoor", items: ["Bikes", "Scooters", "Playsets", "Sports"] }
      ]
    },
  ];

  const tabs = [
    { label: "Products", hasMenu: true },
    { label: "Link One", hasMenu: false },
    { label: "Link Two", hasMenu: false },
    { label: "Link Three", hasMenu: false },
    { label: "Link Four", hasMenu: false },
    { label: "Link Five", hasMenu: false }
  ];

  $: baseTabsPerPage = getBaseTabsPerPage(windowWidth);
  $: tabsPerPage = findEvenItemsPerPage(baseTabsPerPage, tabs.length, 2, 6);
  $: tabTotalPages = Math.ceil(tabs.length / tabsPerPage);
  $: visibleTabs = tabs.slice(tabPage * tabsPerPage, (tabPage + 1) * tabsPerPage);
  $: showTabArrows = tabTotalPages > 1;
  $: if (tabPage >= tabTotalPages) tabPage = Math.max(0, tabTotalPages - 1);

  function nextTabPage() {
    if (tabPage < tabTotalPages - 1) {
      tabDirection = 'right';
      animateTabs = true;
      tabPage++;
    }
  }
  
  function prevTabPage() {
    if (tabPage > 0) {
      tabDirection = 'left';
      animateTabs = true;
      tabPage--;
    }
  }

  function selectCategory(index) {
    selectedCategory = index;
  }

  function selectTab(index) {
    selectedTab = index;
    clickedCategory = null;
  }

  // Hover menu functions (desktop only)
  function handleCategoryEnter(index) {
    if (isMobile) return;
    clearTimeout(menuTimeout);
    hoveredCategory = index;
    isOverMenu = true;
  }

  function handleCategoryLeave() {
    if (isMobile) return;
    isOverMenu = false;
    menuTimeout = setTimeout(() => {
      if (!isOverMenu && !isOverSubmenu) {
        hoveredCategory = null;
      }
    }, 150);
  }

  function handleSubmenuEnter() {
    if (isMobile) return;
    clearTimeout(menuTimeout);
    isOverSubmenu = true;
  }

  function handleSubmenuLeave() {
    if (isMobile) return;
    isOverSubmenu = false;
    menuTimeout = setTimeout(() => {
      if (!isOverMenu && !isOverSubmenu) {
        hoveredCategory = null;
      }
    }, 150);
  }

  function handleCategoryClick(index, slug) {
    if (isMobile) {
      if (clickedCategory === index) {
        clickedCategory = null;
      } else {
        clickedCategory = index;
      }
    } else {
      navigateToCategory(slug);
    }
  }

  function navigateToCategory(slug) {
    console.log('Navigate to:', slug);
  }

  function navigateToSubcategory(categorySlug, subcategory) {
    console.log('Navigate to:', categorySlug, subcategory);
  }

  function nextBanner() {
    if (currentBanner < banners.length - 1) {
      bannerTransition = true;
      currentBanner++;
    } else {
      bannerTransition = false;
      currentBanner = 0;
      setTimeout(() => { bannerTransition = true; }, 50);
    }
  }

  function prevBanner() {
    if (currentBanner > 0) {
      bannerTransition = true;
      currentBanner--;
    } else {
      bannerTransition = false;
      currentBanner = banners.length - 1;
      setTimeout(() => { bannerTransition = true; }, 50);
    }
  }

  function setBanner(index) {
    bannerTransition = true;
    currentBanner = index;
  }

  $: activeSubmenu = isMobile ? clickedCategory : hoveredCategory;
</script>

<svelte:window bind:innerWidth={windowWidth} />

<div class="bg-white">
  <header class="max-w-7xl mx-auto px-4 sm:px-6 py-3 sm:py-4">
    <div class="flex flex-col sm:flex-row sm:items-center gap-3 sm:gap-4 lg:gap-8">
      <div class="flex items-center justify-between sm:contents">
        <div class="logo">
          <a href="/" class="text-blue-600 font-bold text-lg sm:text-xl">LOGO</a>
        </div>
        <div class="actions flex gap-4 sm:gap-6 text-gray-700 text-sm sm:text-base sm:order-last">
          <a href="/account">Account</a>
          <a href="/favorites">Favorites</a>
          <a href="/cart">Cart</a>
        </div>
      </div>
      <div class="search flex-1">
        <input type="text" placeholder="Search..." class="px-3 sm:px-4 py-2 border border-gray-300 rounded w-full text-sm sm:text-base" />
      </div>
    </div>
  </header>
</div>

<!-- Hero Section with Tabs -->
<section class="bg-blue-600">
  <div class="max-w-7xl mx-auto px-4 sm:px-6">
    <div class="flex items-end justify-center lg:justify-between">
      <div class="relative flex items-end justify-center lg:justify-start">
        {#if showTabArrows}
          <button 
            class="absolute left-0 top-1/2 -translate-y-1/2 -translate-x-full z-10 w-6 h-6 bg-white/20 hover:bg-white/40 rounded flex items-center justify-center text-white disabled:opacity-30 disabled:cursor-not-allowed"
            on:click={prevTabPage}
            disabled={tabPage === 0}
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
            </svg>
          </button>
        {/if}
        
        <div class="flex items-end gap-0">
          {#key tabPage}
            {#each visibleTabs as tab, i}
              {@const actualIndex = tabPage * tabsPerPage + i}
              <button 
                class="px-3 sm:px-6 py-2.5 text-sm sm:text-base font-medium whitespace-nowrap flex items-center justify-center gap-2
                  {selectedTab === actualIndex 
                    ? 'bg-white text-gray-800' 
                    : 'text-white hover:text-blue-200'}
                  {getTabAnimationClass()}"
                style="{getTabAnimationDelay(i)}"
                on:click={() => selectTab(actualIndex)}
                on:animationend={() => animateTabs = false}
              >
                {#if actualIndex === 0}
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                  </svg>
                {/if}
                {tab.label}
              </button>
            {/each}
          {/key}
        </div>
        
        {#if showTabArrows}
          <button 
            class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-full z-10 w-6 h-6 bg-white/20 hover:bg-white/40 rounded flex items-center justify-center text-white disabled:opacity-30 disabled:cursor-not-allowed"
            on:click={nextTabPage}
            disabled={tabPage === tabTotalPages - 1}
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        {/if}
      </div>
      
      <a href="/help" class="hidden lg:flex text-sm whitespace-nowrap text-white hover:text-blue-200 transition-colors items-center gap-1 py-2.5 ml-4">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
        </svg>
        <span>Help</span>
      </a>
    </div>
  </div>
  
  <!-- Content box -->
  <div class="bg-slate-200 pt-0">
    <div class="max-w-7xl mx-auto px-4 sm:px-6">
      <div class="bg-white rounded-b-lg shadow overflow-hidden">
        <div class="relative overflow-hidden">
          <!-- Products tab (index 0) -->
          {#if selectedTab === 0}
            <div class="flex flex-col sm:flex-row h-auto sm:h-80 lg:h-96">
              <!-- Left Menu -->
              <div 
                class="w-full sm:w-56 flex-shrink-0 border-b sm:border-b-0 sm:border-r border-gray-100 relative z-20 bg-white {isMobile && clickedCategory !== null ? 'hidden' : ''}"
                on:mouseleave={handleCategoryLeave}
              >
                <div class="max-h-72 sm:max-h-full overflow-y-auto">
                  {#each menuCategories as cat, j}
                    <button 
                      class="w-full flex items-center gap-3 px-4 py-2.5 text-gray-700 hover:bg-blue-50 hover:text-blue-600 transition-colors text-left {activeSubmenu === j ? 'bg-blue-50 text-blue-600 sm:border-r-2 sm:border-blue-600' : ''}"
                      on:mouseenter={() => handleCategoryEnter(j)}
                      on:click={() => handleCategoryClick(j, cat.slug)}
                    >
                      <span class="text-lg">{cat.icon}</span>
                      <span class="text-sm flex-1">{cat.label}</span>
                      <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                      </svg>
                    </button>
                  {/each}
                </div>
              </div>

              <!-- Mobile submenu -->
              {#if isMobile && clickedCategory !== null}
                <div class="w-full bg-white">
                  <div class="p-4 border-b border-gray-100">
                    <button 
                      class="flex items-center gap-2 text-blue-600 font-medium"
                      on:click={() => clickedCategory = null}
                    >
                      <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                      </svg>
                      Back to Categories
                    </button>
                  </div>
                  <div class="p-4">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 flex items-center gap-2">
                      <span>{menuCategories[clickedCategory].icon}</span>
                      {menuCategories[clickedCategory].label}
                    </h3>
                    <div class="grid grid-cols-2 gap-4">
                      {#each menuCategories[clickedCategory].subcategories as subcat}
                        <div>
                          <h4 class="font-medium text-gray-800 mb-2 text-sm">{subcat.name}</h4>
                          <ul class="space-y-1">
                            {#each subcat.items as item}
                              <li>
                                <a 
                                  href="/category/{menuCategories[clickedCategory].slug}/{item.toLowerCase().replace(/\s+/g, '-')}"
                                  class="text-sm text-gray-600 hover:text-blue-600 active:text-blue-700"
                                  on:click|preventDefault={() => navigateToSubcategory(menuCategories[clickedCategory].slug, item)}
                                >
                                  {item}
                                </a>
                              </li>
                            {/each}
                          </ul>
                        </div>
                      {/each}
                    </div>
                    <a 
                      href="/category/{menuCategories[clickedCategory].slug}"
                      class="mt-4 block text-center py-2 bg-blue-600 text-white rounded-lg font-medium hover:bg-blue-700 transition-colors"
                      on:click|preventDefault={() => navigateToCategory(menuCategories[clickedCategory].slug)}
                    >
                      View All {menuCategories[clickedCategory].label}
                    </a>
                  </div>
                </div>
              {/if}

              <!-- Banner / Submenu area - Desktop only -->
              <div class="flex-1 relative hidden sm:block">
                <!-- Desktop hover submenu -->
                {#if hoveredCategory !== null}
                  <div 
                    class="absolute inset-0 bg-white z-30"
                    on:mouseenter={handleSubmenuEnter}
                    on:mouseleave={handleSubmenuLeave}
                  >
                    <div class="p-6 h-full overflow-auto">
                      <h3 class="text-lg font-semibold text-gray-800 mb-4 flex items-center gap-2">
                        <span>{menuCategories[hoveredCategory].icon}</span>
                        {menuCategories[hoveredCategory].label}
                      </h3>
                      <div class="grid grid-cols-2 lg:grid-cols-4 gap-6">
                        {#each menuCategories[hoveredCategory].subcategories as subcat}
                          <div>
                            <h4 class="font-medium text-gray-800 mb-2 text-sm">{subcat.name}</h4>
                            <ul class="space-y-1">
                              {#each subcat.items as item}
                                <li>
                                  <a 
                                    href="/category/{menuCategories[hoveredCategory].slug}/{item.toLowerCase().replace(/\s+/g, '-')}"
                                    class="text-sm text-gray-600 hover:text-blue-600 hover:underline"
                                    on:click|preventDefault={() => navigateToSubcategory(menuCategories[hoveredCategory].slug, item)}
                                  >
                                    {item}
                                  </a>
                                </li>
                              {/each}
                            </ul>
                          </div>
                        {/each}
                      </div>
                    </div>
                  </div>
                {/if}

                <!-- Banner slider -->
                <div class="absolute inset-0 overflow-hidden">
                  <div 
                    class="flex h-full ease-in-out {bannerTransition ? 'transition-transform duration-500' : ''}"
                    style="transform: translateX(-{currentBanner * (100 / banners.length)}%); width: {banners.length * 100}%;"
                  >
                    {#each banners as banner}
                      <div 
                        class="flex-shrink-0 h-full relative bg-gradient-to-br {banner.gradient}"
                        style="width: {100 / banners.length}%;"
                      >
                        <div class="absolute inset-0 overflow-hidden">
                          <div class="absolute top-10 right-10 w-40 h-40 bg-white/10 rounded-full blur-3xl"></div>
                          <div class="absolute bottom-10 left-10 w-56 h-56 bg-white/10 rounded-full blur-3xl"></div>
                          <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-72 h-72 bg-white/5 rounded-full blur-3xl"></div>
                        </div>
                        
                        <div class="relative z-10 h-full flex flex-col items-center justify-center text-white p-8">
                          <h2 class="text-3xl lg:text-5xl font-bold text-center mb-4 drop-shadow-lg">{banner.title}</h2>
                          <p class="text-lg lg:text-xl text-center text-white/90 mb-6 drop-shadow">{banner.subtitle}</p>
                          <button class="px-8 py-3 bg-white text-gray-800 font-semibold rounded-full hover:bg-gray-100 transition-colors shadow-lg">
                            Shop Now
                          </button>
                        </div>
                      </div>
                    {/each}
                  </div>
                  
                  <div class="absolute bottom-4 right-4 flex gap-2 z-20">
                    {#each banners as _, k}
                      <button 
                        class="w-3 h-3 rounded-full transition-all {currentBanner === k ? 'bg-white scale-110' : 'bg-white/50 hover:bg-white/70'}"
                        on:click={() => setBanner(k)}
                      ></button>
                    {/each}
                  </div>

                  <button 
                    class="absolute left-4 top-1/2 -translate-y-1/2 w-10 h-10 bg-white/20 hover:bg-white/40 rounded-full flex items-center justify-center text-white z-20 transition-colors"
                    on:click={prevBanner}
                  >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
                    </svg>
                  </button>
                  <button 
                    class="absolute right-4 top-1/2 -translate-y-1/2 w-10 h-10 bg-white/20 hover:bg-white/40 rounded-full flex items-center justify-center text-white z-20 transition-colors"
                    on:click={nextBanner}
                  >
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                    </svg>
                  </button>
                </div>
              </div>
            </div>
          {:else}
            <!-- Other tabs content -->
            <div class="h-72 sm:h-80 lg:h-96 flex items-center justify-center bg-white">
              <div class="text-center">
                <h2 class="text-2xl sm:text-3xl font-semibold text-gray-800 mb-2">{tabs[selectedTab].label}</h2>
                <p class="text-gray-500">This is the {tabs[selectedTab].label} page content</p>
              </div>
            </div>
          {/if}
        </div>
      </div>
    </div>
  </div>
</section>

<main class="min-h-screen bg-slate-200 py-4 sm:py-8">
  <!-- Categories slider -->
  <section class="mb-8 sm:mb-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6">
      <h2 class="text-lg sm:text-xl font-semibold mb-3 sm:mb-4 text-gray-800">{categories.title}</h2>
    </div>
    <div class="max-w-7xl mx-auto relative {buttonsInside ? 'px-4 sm:px-6' : 'px-6'}">
      <button
        class="absolute top-1/2 -translate-y-1/2 z-10 w-8 h-14 rounded-lg shadow flex items-center justify-center text-gray-400 hover:bg-white hover:text-gray-600 disabled:opacity-30 disabled:cursor-not-allowed transition-all {buttonsInside ? 'left-2 bg-white/90' : 'left-0 -translate-x-1/2 bg-white'}"
        on:click={prevCategory}
        disabled={categoryPage === 0}
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
        </svg>
      </button>
      
      <div class="overflow-hidden">
        <div 
          class="flex transition-transform duration-300 ease-in-out"
          style="transform: translateX(-{categoryPage * (100 / categoryTotalPages)}%); width: {categoryTotalPages * 100}%;"
        >
          {#each Array(categoryTotalPages) as _, pageIdx}
            <div 
              class="flex-shrink-0 flex gap-2 sm:gap-3 lg:gap-4" 
              style="width: {100 / categoryTotalPages}%;"
            >
              {#each categories.items.slice(pageIdx * categoryItemsPerPage, (pageIdx + 1) * categoryItemsPerPage) as item (item.id)}
                <div class="flex-1 aspect-square bg-white rounded-lg shadow flex items-center justify-center min-w-0">
                  <span class="text-gray-300 text-xs sm:text-sm">IMG</span>
                </div>
              {/each}
            </div>
          {/each}
        </div>
      </div>
      
      <button
        class="absolute top-1/2 -translate-y-1/2 z-10 w-8 h-14 rounded-lg shadow flex items-center justify-center text-gray-400 hover:bg-white hover:text-gray-600 disabled:opacity-30 disabled:cursor-not-allowed transition-all {buttonsInside ? 'right-2 bg-white/90' : 'right-0 translate-x-1/2 bg-white'}"
        on:click={nextCategory}
        disabled={categoryPage === categoryTotalPages - 1}
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
        </svg>
      </button>
    </div>
  </section>

  <!-- Featured products rows -->
  <div class="flex flex-col gap-8 sm:gap-12">
    {#each rows as row, rowIndex}
      <section>
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <h2 class="text-lg sm:text-xl font-semibold mb-3 sm:mb-4 text-gray-800">{row.title}</h2>
        </div>
        <div class="max-w-7xl mx-auto relative {buttonsInside ? 'px-4 sm:px-6' : 'px-6'}">
          <button
            class="absolute top-1/2 -translate-y-1/2 z-10 w-8 h-20 sm:w-10 sm:h-24 lg:w-10 lg:h-28 rounded-lg shadow flex items-center justify-center text-gray-400 hover:bg-white hover:text-gray-600 disabled:opacity-30 disabled:cursor-not-allowed transition-all {buttonsInside ? 'left-2 bg-white/90' : 'left-0 -translate-x-1/2 bg-white'}"
            on:click={() => prevPage(rowIndex)}
            disabled={currentPages[rowIndex] === 0}
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/>
            </svg>
          </button>
          
          <div class="flex gap-2 sm:gap-3 lg:gap-4">
            {#key currentPages[rowIndex]}
              {#each rowVisibleProducts[rowIndex] as product, i (product.id)}
                <div 
                  class="flex-1 aspect-[3/4] bg-white rounded-lg shadow flex items-center justify-center min-w-0 {getAnimationClass(rowIndex)}"
                  style="{getAnimationDelay(rowIndex, i)}"
                  on:animationend={() => { animateProducts[rowIndex] = false; animateProducts = animateProducts; }}
                >
                  <span class="text-gray-300 text-xs sm:text-sm">IMG</span>
                </div>
              {/each}
            {/key}
          </div>
          
          <button
            class="absolute top-1/2 -translate-y-1/2 z-10 w-8 h-20 sm:w-10 sm:h-24 lg:w-10 lg:h-28 rounded-lg shadow flex items-center justify-center text-gray-400 hover:bg-white hover:text-gray-600 disabled:opacity-30 disabled:cursor-not-allowed transition-all {buttonsInside ? 'right-2 bg-white/90' : 'right-0 translate-x-1/2 bg-white'}"
            on:click={() => nextPage(rowIndex)}
            disabled={currentPages[rowIndex] === rowTotalPages[rowIndex] - 1}
          >
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
          </button>
        </div>
        <div class="flex justify-center gap-1.5 sm:gap-2 mt-4 sm:mt-6">
          {#each Array(rowTotalPages[rowIndex]) as _, i}
            <button
              class="w-2 h-2 sm:w-2.5 sm:h-2.5 rounded-full transition-colors {currentPages[rowIndex] === i ? 'bg-blue-500' : 'bg-gray-400 hover:bg-gray-500'}"
              on:click={() => setPage(rowIndex, i)}
            />
          {/each}
        </div>
      </section>
    {/each}
  </div>
</main>

<style>
  @keyframes slideInRight {
    from {
      opacity: 0;
      transform: translateX(20px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }
  
  @keyframes slideInLeft {
    from {
      opacity: 0;
      transform: translateX(-20px);
    }
    to {
      opacity: 1;
      transform: translateX(0);
    }
  }
  
  @keyframes slideInDown {
    from {
      opacity: 0;
      transform: translateY(-15px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
  
  .animate-slideInRight {
    animation: slideInRight 0.25s ease-out forwards;
    opacity: 0;
  }
  
  .animate-slideInLeft {
    animation: slideInLeft 0.25s ease-out forwards;
    opacity: 0;
  }
  
  .animate-slideInDown {
    animation: slideInDown 0.25s ease-out forwards;
    opacity: 0;
  }
</style>

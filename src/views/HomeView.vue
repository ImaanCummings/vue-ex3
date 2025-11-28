<script setup>
import { ref, computed } from 'vue'

const search = ref('')
const sortOrder = ref('none') 

const properties = ref([
  {
    title: 'Charming 3-Bedroom in a Secure Estate',
    location: 'Capricorn, Cape Town',
    price: 'R17 500 / month',
    propertyType: 'House (in secure complex)',
    image: 'https://images.pp.co.za/listing/11514886/G8xP6actzBZOxmqhP6fwe4/600/450/contain/jpegorpng',
    available: true
  },
  {
    title: 'Ground Floor 2 Bedroom Apartment',
    location: 'Parow, Cape Town',
    price: 'R11 750 / month',
    propertyType: 'Apartment',
    image: 'https://images.prop24.com/369471556/Crop600x400',
    available: false
  },
  {
    title: 'Private Flatlet with Separate Entrance',
    location: 'Plattekloof, Cape Town',
    price: 'R9 000 / month',
    propertyType: 'Flatlet',
    image: 'https://travelground.imgix.net/AAEAAQAAAAAAAAAAAAAAd3908f84591e7da75416da51e4b0f4d0665cd07c74d851ef2017463c89afe5887958de5b250cf0e4d30e170e22c83e773afd?fit=crop&auto=enhance,format,compress&q=80&w=1600&ar=1:1',
    available: true
  },
  {
    title: '2-Bedroom Ground Floor Flat',
    location: 'Pelikan Heights',
    price: 'R7 000 / month',
    propertyType: 'Apartment',
    image: 'https://www.maramani.com/cdn/shop/files/2bedroomapartmentbuilding-ID28401Image3.jpg?v=1686554562&width=2048',
    available: true
  },
  {
    title: 'Charming finished 3 Bedroom Townhouse',
    location: 'Lansdowne',
    price: 'R11 500 / month',
    propertyType: 'Townhouse',
    image: 'https://images.prop24.com/363889928',
    available: true
  },
  {
    title: 'Compact 1-Bedroom House',
    location: 'Diep Rivier',
    price: 'R9 500 / month',
    propertyType: 'House',
    image: 'https://i0.wp.com/samhouseplans.com/wp-content/uploads/2020/01/One-Bedroom-House-Plans-21x21-Feet-6.5x6.5m-12.jpg?fit=1280%2C720&ssl=1',
    available: true
  },
  {
    title: '6-Bedroom Family Home',
    location: 'Plumstead',
    price: 'R25 000 / month',
    propertyType: 'House',
    image: 'https://cdn.houseplansservices.com/product/83ir8ave2phsk0o5209r2h50o8/w800x533.jpg?v=2',
    available: true
  },
  {
    title: '2-Bedroom Apartment',
    location: 'Greenpoint',
    price: 'R15 000 / month',
    propertyType: 'Apartment',
    image: 'https://www.myroof.co.za/prop_static/MR239356/p/b/2028556.jpg',
    available: false
  },
  {
    title: 'Standard 3-Bedroom Apartment in Gated Community',
    location: 'Parklands',
    price: 'R13 500 / month',
    propertyType: 'Apartment',
    image: 'https://images.prop24.com/369483014/Crop600x400',
    available: true
  },
  {
    title: 'Basic Studio Flat',
    location: ' Woodstock',
    price: 'R6 000 / month',
    propertyType: 'Studio Apartment',
    image: 'https://cf.bstatic.com/xdata/images/hotel/max1024x768/477657278.jpg?k=ef5b0b7e195090949e91da340dd43f75254c3a4f0851d1ab80f9649fd9aa0f9d&o=',
    available: true
  },
  {
    title: '5-Bedroom Family Home with Garden Space',
    location: 'Durbanville',
    price: 'R20 000 / month',
    propertyType: 'House',
    image: 'https://www.findmy.co.za/assets/uploads/property/f_57d9694bdae14343b0e0d100a2111129.jpg',
    available: true
  },
  {
    title: '2-Sleeper University Residience',
    location: 'Mowbray',
    price: 'R7 500 / month',
    propertyType: 'Apartment',
    image: 'https://stayandconnect.uct.ac.za/sites/default/files/styles/letterbox_lg/public/media/images/stayandconnect_uct_ac_za/stay-and-connect-avenue-road-room-sleeps-2_0.jpg?h=f5d617de&itok=XVb8HF9q',
    available: true
  },

])

const filteredProperties = computed(() => {
  const q = search.value.trim().toLowerCase()
  if (!q) return properties.value
  return properties.value.filter(p =>
    [p.title, p.location].some(field =>
      field.toLowerCase().includes(q)
    )
  )
})


const parsePrice = (priceStr) => {
  if (!priceStr) return 0
  const numPart = String(priceStr).split('/')[0] 
  const cleaned = numPart.replace(/[^\d.]/g, '')
  return parseFloat(cleaned) || 0
}

const sortedProperties = computed(() => {
  const list = filteredProperties.value.slice()
  if (sortOrder.value === 'none') return list
  list.sort((a, b) => parsePrice(a.price) - parsePrice(b.price))
  if (sortOrder.value === 'high') list.reverse()
  return list
})
</script>

<template>

 <div class="home">
  <header>
    <h1>Homes & Beyond</h1>
    <p>More Than Just a Rental, It's an Experience.</p>
  </header>

 
    

    <div class="search-wrap">
      <input
        v-model="search"
        type="search"
        placeholder="Search by title or location..."
        class="search-input"
      />
      <small v-if="search && filteredProperties.length === 0">No results found.</small>
      <div class="sort-wrap">
        <span>Sort:</span>
        <button
          :class="{ active: sortOrder === 'low' }"
          @click="sortOrder = 'low'"
        >Low → High</button>
        <button
          :class="{ active: sortOrder === 'high' }"
          @click="sortOrder = 'high'"
        >High → Low</button>
        <button
          :class="{ active: sortOrder === 'none' }"
          @click="sortOrder = 'none'"
        >None</button>
      </div>
    </div>
  </div>

  <div class="property-catalogue">
    <div
      class="property-card"
      v-for="prop in sortedProperties"
      :key="prop.title"
    >
    
      <div v-if="prop.available === false" class="ribbon">Not Available</div>

      <img :src="prop.image" :alt="prop.title" class="property-image" />
      <div class="card-info">
        <h2 class="title">{{ prop.title }}</h2>
        <p class="location">{{ prop.location }}</p>
        <h3 class="price">{{ prop.price }}</h3>
        <p class="property-type">{{ prop.propertyType }}</p>
      </div>
    </div>
  </div>
</template>

<style>
.home {
  padding: 20px;
  font-family: Arial, sans-serif;
  line-height: 1.6;
  color: rgb(255, 255, 255);
  text-align: center;
  background-color: #000000af;
}

.search-wrap {
  margin: 16px auto;
  max-width: 700px;
}

.search-input {
  width: 100%;
  padding: 10px 14px;
  border-radius: 8px;
  border: 1px solid #ccc;
  font-size: 16px;
}

.sort-wrap {
  display: inline-flex;
  gap: 8px;
  align-items: center;
  margin-top: 10px;
}

.sort-wrap button {
  padding: 6px 10px;
  border-radius: 6px;
  border: 1px solid #ccc;
  background: transparent;
  color: #fff;
  cursor: pointer;
}

.sort-wrap button.active {
  background: #d5c80c;
  color: #000;
}

.property-catalogue {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  justify-content: center;
  padding: 20px;
}

.property-card {
  position: relative; 
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 12px;
  background-color: #000000af;
  width: 300px;
  min-height: 360px;
  color: #fff;
}


.ribbon {
  position: absolute;
  top: 8px;
  left: -40px;
  transform: rotate(-35deg);
  background: #d60000;
  color: #fff;
  padding: 6px 60px;
  font-weight: 700;
  letter-spacing: 0.5px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.3);
  pointer-events: none;
  z-index: 10;
}


.badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: #e63946;
  color: #fff;
  padding: 6px 8px;
  border-radius: 6px;
  font-weight: 700;
  z-index: 10;
}

.property-image {
  width: 100%;
  height: 180px;
  object-fit: cover;
  border-radius: 6px;
  display: block;
  margin-bottom: 8px;
}

.card-info .title {
  font-size: 18px;
  margin: 6px 0;
}

.property-card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
 scale: 1.02;
  transition: all 0.3s ease-in-out;
}
</style>

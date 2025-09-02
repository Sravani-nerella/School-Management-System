# SchoolSearch - UniformApp.in Clone

A complete clone of uniformapp.in/schoolsearch.php built with Next.js, featuring a modern school search and directory system.

## 🌟 Features

### **School Search & Discovery**
- **Advanced Search**: Search schools by name, city, or area
- **Smart Filtering**: Filter by city, board, grade, and price range
- **Responsive Grid**: Ecommerce-style school cards with ratings
- **Real-time Results**: Instant search results with live filtering

### **School Details**
- **Comprehensive Profiles**: Detailed school information pages
- **Multiple Tabs**: Overview, Facilities, Achievements, and Admission
- **Interactive Elements**: Apply buttons, contact forms, and brochures
- **Rich Content**: School descriptions, facilities, and achievements

### **School Registration**
- **Easy Registration**: Simple form for schools to join the directory
- **Image Upload**: Support for school photos and branding
- **Validation**: Form validation with error handling
- **Admin Review**: Schools are reviewed before going live

### **Modern UI/UX**
- **Responsive Design**: Works perfectly on all devices
- **Beautiful Interface**: Modern design with smooth animations
- **User-Friendly**: Intuitive navigation and search experience
- **Professional Look**: Clean, corporate design aesthetic

## 🚀 Tech Stack

- **Frontend**: Next.js 14 + React + TypeScript
- **Styling**: Tailwind CSS with custom components
- **State Management**: React Hooks for local state
- **Form Handling**: react-hook-form with Yup validation
- **Icons**: Heroicons and custom SVG icons
- **Responsive**: Mobile-first design approach

## 📱 Pages & Routes

### **1. Home Page (`/`)**
- Hero section with main search bar
- Advanced filtering options
- School grid with ratings and details
- Responsive card layout

### **2. School Detail (`/school/[id]`)**
- Comprehensive school information
- Tabbed interface (Overview, Facilities, Achievements, Admission)
- Contact and application buttons
- Rich content sections

### **3. Add School (`/add-school`)**
- School registration form
- Image upload functionality
- Form validation
- Success/error messaging

## 🎨 Design Features

### **Search & Filter System**
- Large hero search bar
- Multiple filter dropdowns
- Real-time filtering
- Clear filters option

### **School Cards**
- Rating display with stars
- Key information (board, grade, fees)
- Action buttons (View Details, Apply Now)
- Hover effects and animations

### **School Detail Pages**
- Hero image section
- Information sidebar
- Tabbed content navigation
- Call-to-action buttons

## 🛠️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd school-management
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📊 Sample Data

The application includes sample school data for demonstration:
- The Paras World School, Gurgaon
- Delhi Public School, Sector 45
- Shiv Nadar School, Faridabad
- Amity International School, Noida
- Ryan International School, Greater Noida
- GD Goenka World School, Sohna

## 🔧 Customization

### **Adding New Schools**
- Use the `/add-school` form
- Schools are stored in local state (can be connected to API)
- Image upload support included

### **Modifying Search Filters**
- Update filter options in the main page
- Modify filter logic in the filtering function
- Add new filter categories as needed

### **Styling Changes**
- Modify Tailwind classes in components
- Update color schemes and themes
- Customize animations and transitions

## 📱 Responsive Features

- **Mobile**: Single column layout, touch-friendly
- **Tablet**: Adaptive grid layouts
- **Desktop**: Multi-column grids with hover effects
- **All Devices**: Optimized search and navigation

## 🎯 Key Components

### **SearchBar**
- Large hero search input
- Instant search functionality
- Responsive design

### **FilterPanel**
- Multiple filter dropdowns
- Clear filters option
- Real-time filtering

### **SchoolCard**
- Rating display
- Key information
- Action buttons
- Hover effects

### **SchoolDetail**
- Tabbed interface
- Rich content sections
- Contact forms
- Application buttons

## 🚀 Future Enhancements

- **Database Integration**: Connect to MySQL/PostgreSQL
- **User Authentication**: School admin accounts
- **Image Storage**: Cloud storage for school images
- **Reviews & Ratings**: Student and parent reviews
- **Comparison Tool**: Compare multiple schools
- **Notifications**: Email alerts for applications
- **Analytics**: School performance metrics

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

For support or questions, please open an issue in the repository.

---

**Built with ❤️ using Next.js and Tailwind CSS**

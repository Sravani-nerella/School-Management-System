# Quick Start Guide

Get your School Management System up and running in minutes!

## Prerequisites

- ✅ Node.js 18+ installed
- ✅ MySQL Server running
- ✅ MySQL user with CREATE DATABASE privileges

## Step 1: Install Dependencies

```bash
npm install
```

## Step 2: Set Up Database

1. **Create environment file:**
   ```bash
   cp env.example .env.local
   ```

2. **Edit `.env.local` with your MySQL credentials:**
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_actual_password
   DB_NAME=school_management
   DB_PORT=3306
   ```

3. **Run database setup:**
   ```bash
   npm run setup-db
   ```

## Step 3: Start Development Server

```bash
npm run dev
```

## Step 4: Open Your Browser

Navigate to [http://localhost:3000](http://localhost:3000)

## What You'll See

- **Home Page**: Overview with navigation buttons
- **Add School**: Form to input school information
- **Show Schools**: Grid display of all schools

## Testing the System

1. **Add a School**: Go to "Add New School" and fill out the form
2. **Upload Image**: Select a school image (JPG, PNG, etc.)
3. **View Results**: Go to "View Schools" to see your entry
4. **Search & Filter**: Use the search bar and filters to find schools

## Troubleshooting

### Database Connection Issues
- Ensure MySQL server is running
- Check credentials in `.env.local`
- Verify user has CREATE DATABASE privileges

### Image Upload Issues
- Check if `public/schoolImages` folder exists
- Ensure proper file permissions

### Form Validation Errors
- All fields are required
- Email must be valid format
- Contact number should be numeric

## Next Steps

- Customize the styling in Tailwind classes
- Add more validation rules
- Implement user authentication
- Add school editing/deletion features

## Need Help?

Check the main [README.md](README.md) for detailed documentation.
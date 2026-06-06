# PlateTrace

## Overview

PlateTrace is a mobile app that allows users to photograph dishes they've eaten and reverse-engineer their ingredients, preparation methods, and discover which restaurants or chefs make the best versions. Using AI image recognition, community reviews, and restaurant data, PlateTrace bridges the gap between food discovery and culinary investigation.

## Tech Stack

- **Frontend**: React Native with Expo for cross-platform iOS/Android deployment
- **Backend**: Node.js/Express with PostgreSQL for user data, recipes, and restaurant metadata
- **AI/ML**: Google Vision API for ingredient detection; OpenAI API for recipe generation and dish analysis
- **Image Storage**: AWS S3 or Firebase Storage for user-uploaded dish photos
- **Real-time**: Firebase Realtime Database for live reviews and ratings

## Features

1. **Photo-to-Recipe Recognition** — Snap a photo of any dish and receive instant ingredient lists, estimated preparation methods, and nutritional information via AI analysis

2. **Restaurant Comparison** — Search and compare restaurants that serve similar dishes, with ratings, reviews, and cost analysis

3. **Community Reviews** — Users rate and review specific dishes from restaurants, with photos and detailed feedback on taste, authenticity, and presentation

4. **Recipe Reverse Engineering** — Get step-by-step estimated recipes based on the photographed dish, with difficulty ratings and prep time

5. **Saved Favorites** — Create personal collections of dishes discovered, restaurants visited, and recipes to try

6. **Search & Discovery** — Browse dishes by cuisine type, ingredients, dietary restrictions, or location to find similar offerings

7. **Chef & Restaurant Profiles** — Follow chefs and restaurants to get notifications about new dishes, special menus, and culinary events

8. **Nutritional & Allergen Tracking** — View estimated calories, macros, and allergen information for photographed dishes

## Key Screens

- **Home/Camera Screen** — Primary interface with camera button, recent dishes, trending discoveries
- **Dish Detail Screen** — Full analysis including AI-generated recipe, ingredients, restaurants serving it, community reviews
- **Restaurant Comparison Screen** — Side-by-side restaurant ratings, dish variations, pricing, and user reviews
- **User Profile & History** — Personal dish history, saved favorites, followed chefs, achievement badges
- **Explore/Discovery Screen** — Browse by cuisine, trending dishes, nearby restaurants, personalized recommendations

## Core Components

- **CameraCapture Component** — Camera integration with photo preview, flash control, and upload management
- **DishAnalysisCard Component** — Displays AI-generated ingredients, recipe steps, and nutritional data with expandable sections
- **RestaurantComparator Component** — Reusable comparison widget showing multiple restaurant options with ratings and pricing
- **ReviewFeed Component** — Scrollable list of community reviews with photos, ratings, and user profiles

## Roadmap

### Week 1

- Set up Expo project, configure navigation (React Navigation), and establish Firebase/backend connectivity
- Implement Camera component with photo capture, preview, and S3 upload pipeline
- Design and build Home, Camera, and basic Profile screens with navigation flow

### Week 2-3

- Integrate Google Vision API for ingredient detection and OpenAI API for recipe generation
- Build Dish Detail screen with dynamic AI analysis display and loading states
- Develop Restaurant Search and Comparison screens with mock data; connect to PostgreSQL backend
- Create Review submission form and review feed display with user ratings

### Week 4+

- Implement user authentication (Firebase Auth), saved favorites persistence, and user profile editing
- Add real-time notifications for followed chefs/restaurants using Firebase Cloud Messaging
- Deploy to Expo Go for iOS/Android testing; optimize performance and prepare for App Store/Play Store submission
- Build analytics dashboard, refine recommendation algorithm based on user behavior, and launch beta testing program

## Monetisation

- **Freemium Model**: Free tier includes 5 dish analyses/day; Premium ($4.99/month) for unlimited analyses and advanced filters
- **Restaurant Partnerships**: Premium restaurant listings and sponsored placements in comparison results
- **Affiliate Links**: Commission on recipe ingredient purchases through integrated grocery delivery partners
- **In-App Advertising**: Non-intrusive banner ads in free tier; removed in Premium
- **B2B API Access**: License dish recognition and recipe data to food delivery platforms and culinary schools
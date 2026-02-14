# 📦 Frontend Structure
**Frontend: Next.js + TypeScript**
```
frontend/src/
├── app/                          # App Router (Next.js pages)
│   ├── page.tsx                  # Root redirect (auth-aware)
│   ├── login/page.tsx            # Login page
│   ├── signup/page.tsx           # User & trainer registration
│   ├── dashboard/page.tsx        # Main dashboard (protected)
│   ├── profile/
│   │   └── [id]/page.tsx         # Public profile view
│   ├── programs/
│   │   ├── page.tsx              # Browse programs
│   │   ├── create/page.tsx       # Create program (trainer)
│   │   └── [id]/page.tsx         # Program detail
│   ├── schedule/page.tsx         # Workout calendar
│   ├── sessions/page.tsx         # Workout history
│   └── recommendations/page.tsx  # AI recommendations
│
├── components/                   # Reusable UI components
│   ├── ui/
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Modal.tsx
│   │   ├── Alert.tsx
│   │   └── Card.tsx
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   ├── Sidebar.tsx
│   │   └── ProtectedRoute.tsx
│   ├── programs/
│   │   ├── ProgramCard.tsx
│   │   ├── ProgramBuilder.tsx
│   │   └── ExerciseEditor.tsx
│   └── schedule/
│       ├── CalendarView.tsx
│       └── WorkoutDayCard.tsx
│
├── contexts/                     # Global state management
│   ├── AuthContext.tsx
│   ├── ThemeContext.tsx
│   └── ScheduleContext.tsx
│
├── library/                      # Utilities & API layer
│   ├── api.ts                    # Central API client
│   ├── authAPI.ts
│   ├── programAPI.ts
│   ├── profileAPI.ts
│   ├── scheduleAPI.ts
│   ├── sessionAPI.ts
│   └── recommendationAPI.ts
│
└── styles/
    └── globals.css
```

# 🖥 Backend Structure
**Backend: Django + Django REST Framework**

```
backend/
├── api/
│   ├── models.py
│   ├── views.py
│   ├── serializers.py
│   ├── urls.py
│   ├── permissions.py
│   ├── authentication.py
│   ├── services/
│   │   ├── recommendation_engine.py
│   │   ├── schedule_generator.py
│   │   └── session_tracker.py
│   └── tests/
│       ├── test_authentication.py
│       ├── test_profiles.py
│       ├── test_programs.py
│       ├── test_exercise_templates.py
│       ├── test_schedule.py
│       ├── test_sessions.py
│       └── test_recommendations.py
│
├── manage.py
├── requirements.txt
├── settings.py
└── .env
```


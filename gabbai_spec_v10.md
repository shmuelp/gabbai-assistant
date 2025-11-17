# Gabbai Assistant App Specification

## Version
- **Date**: November 16, 2025
- **Version**: v10

## Changelog

### v10 (November 16, 2025)
**Major Changes:**
- **Migrated from Vite to Expo**: Complete framework change for better single-codebase support
- **Navigation**: Switched to Expo Router (file-based routing) from react-navigation
- **Testing**: Migrated from Vitest to Jest for better Expo integration
- **Icons**: Changed to @expo/vector-icons from react-native-vector-icons + Lucide
- **Removed**: react-native-gesture-handler (not needed for this project)
- **Added**: Complete Expo configuration examples (app.json, fonts, PWA)
- **Added**: EAS build instructions for free tier usage
- **Added**: 2-day POC requirements to validate stack

**Bug Fixes:**
- Fixed storage platform detection (AsyncStorage works uniformly in Expo)
- Removed duplicate vite.config.ts sections
- Fixed Gelilah labeling to match Hagbah (both use "(1)" and "(2)")
- Corrected version header

**Clarifications:**
- Tribe selection: No filtering, visual indicator with 1-minute timeout
- Session reset: Occurs on app open after date/service change, or when switching services
- Service notifications: Banner style, non-blocking, dismissible, no sound/vibration
- Log pruning: Automatic on startup for entries >7 days old
- Language: English-only UI for v1 (bilingual honor display and tribe selection)
- "Other" section: Preset list (currently Brit Milah only), part of complete list
- Test coverage: Overall target lowered to ≥85%
- Complete JSON schema definitions for configuration import/export
- Complete caching implementation with examples

### v9 (October 26, 2025)
- Restored v6 content for tribe selection, fonts, accessibility
- Added code examples for zmanim and storage
- Corrected Pizmon spelling

### v8 (October 26, 2025)
- Simplified some sections
- Updated service determination logic

---

## Overview
The **Gabbai Assistant** is a Progressive Web App (PWA) and native mobile application designed to assist a Gabbai in assigning roles and distributing honors during Orthodox Jewish prayer services, particularly in situations where verbal communication is prohibited. The app supports Shacharit, Mincha, Maariv, and Selichot services on weekdays (excluding Shabbat and holidays when mobile device use is prohibited). It provides lists of honors, facilitates non-verbal communication for assignments, and includes a tribe selection feature. The app is built using **Expo** (React Native framework) with **Expo Router** for navigation and **Jest** for testing, targeting ≥85% overall test coverage and 100% for critical E2E paths. The single codebase supports web (PWA), Android, and iOS platforms, targeting mobile devices (primarily phone-sized).

**Goals (in order)**:
1. Maintain a single codebase for PWA and native apps using Expo.
2. Use modern paradigms and clean architecture.
3. Keep design and logic simple.
4. Ensure smooth performance on low-end devices.

**Note**: This project serves as a proof-of-concept for future, more complex projects requiring single-codebase web+native support with solo maintenance.

---

## Technical Requirements

### Framework and Build System
- **Framework**: Expo (React Native) with single codebase for web, Android, and iOS
- **Expo SDK Version**: Target latest stable (currently 51+)
- **Navigation**: Expo Router (file-based routing)
- **Language**: TypeScript (required for type safety and maintainability)
- **Build System**: 
  - Expo CLI for development
  - EAS (Expo Application Services) for production builds
  - Metro bundler (managed by Expo)

### Testing
- **Unit Tests**: Jest with `@testing-library/react-native`
- **E2E Tests**: Playwright (required) for web PWA critical paths
- **Optional**: Detox for native app E2E testing
- **Coverage Goals**:
  - Core logic (e.g., zmanim, session reset): ≥95%
  - Feature logic (e.g., assignments, notifications): ≥85%
  - UI components: ~70%
  - **Overall: ≥85%**
  - Critical E2E paths: 100%
  - Focus on 100% coverage for critical paths like zmanim and assignments

### PWA Features
- Offline support with full functionality once assets are cached
- Installable on mobile devices
- Responsive design for phone-sized screens
- Service worker for caching
- Web app manifest with icons and theme colors

### Core Dependencies
```json
{
  "dependencies": {
    "expo": "~51.0.0",
    "expo-router": "~3.5.0",
    "expo-font": "~12.0.0",
    "expo-location": "~17.0.0",
    "expo-constants": "~16.0.0",
    "@react-native-async-storage/async-storage": "~1.23.0",
    "@expo/vector-icons": "^14.0.0",
    "@hebcal/core": "^5.4.0",
    "@hebcal/zmanim": "^1.1.0",
    "react": "18.2.0",
    "react-native": "0.74.0",
    "react-native-web": "~0.19.10"
  },
  "devDependencies": {
    "@testing-library/react-native": "^12.4.0",
    "@testing-library/jest-native": "^5.4.3",
    "jest": "^29.7.0",
    "jest-expo": "~51.0.0",
    "playwright": "^1.40.0",
    "typescript": "^5.3.0"
  }
}
```

### Storage
- **Implementation**: AsyncStorage (works uniformly on web and native in Expo)
- **Data**: Configurations (Default Honors, favorites, font settings, location)
- **Import/Export**: JSON blob (copy/paste) with schema versioning
- **Migration**: Automatic via `migrateSettingsSchema()` function

**Storage Utility** (`src/utils/storage.ts`):
```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

export async function setConfig(key: string, value: any): Promise<void> {
  const stringValue = JSON.stringify(value);
  await AsyncStorage.setItem(key, stringValue);
}

export async function getConfig<T>(key: string): Promise<T | null> {
  const stringValue = await AsyncStorage.getItem(key);
  return stringValue ? JSON.parse(stringValue) : null;
}

export async function removeConfig(key: string): Promise<void> {
  await AsyncStorage.removeItem(key);
}
```

### Configuration Schema

**Settings Schema** (v1):
```typescript
interface SettingsSchema {
  schemaVersion: 1;
  defaultHonors: {
    included: string[]; // Honor IDs from complete list
    excluded: string[]; // Honor IDs explicitly excluded
  };
  favorites: string[]; // Honor IDs marked as favorites
  location: {
    useAutomatic: boolean;
    manual?: {
      latitude: number;
      longitude: number;
      city: string;
    };
  };
  preferences: {
    hebrewFont: 'noto-sans' | 'noto-serif' | 'taamey-frank' | 'assistant';
    fontSize: 'small' | 'medium' | 'large';
    highContrast: boolean;
    preferLandscape: boolean;
  };
}
```

**Future Multi-Location Schema** (v2):
```typescript
interface SettingsSchemaV2 {
  schemaVersion: 2;
  defaultHonors: {
    included: string[];
    excluded: string[];
  };
  favorites: string[];
  locations: {
    saved: Array<{
      id: string;
      name: string;
      latitude: number;
      longitude: number;
    }>;
    activeId: string;
    useAutomatic: boolean;
  };
  preferences: {
    hebrewFont: 'noto-sans' | 'noto-serif' | 'taamey-frank' | 'assistant';
    fontSize: 'small' | 'medium' | 'large';
    highContrast: boolean;
    preferLandscape: boolean;
  };
}
```

**Export Format**:
```json
{
  "schemaVersion": 1,
  "exportDate": "2025-11-16T10:30:00Z",
  "settings": {
    "schemaVersion": 1,
    "defaultHonors": {
      "included": ["kohen-aliyah", "levi-aliyah", "yisrael-aliyah"],
      "excluded": []
    },
    "favorites": ["kohen-aliyah", "hagbah"],
    "location": {
      "useAutomatic": true
    },
    "preferences": {
      "hebrewFont": "noto-sans",
      "fontSize": "large",
      "highContrast": false,
      "preferLandscape": true
    }
  }
}
```

### Expo Configuration

**app.json**:
```json
{
  "expo": {
    "name": "Gabbai Assistant",
    "slug": "gabbai-assistant",
    "version": "1.0.0",
    "orientation": "portrait",
    "icon": "./assets/icon.png",
    "userInterfaceStyle": "light",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#1E3A8A"
    },
    "assetBundlePatterns": [
      "**/*"
    ],
    "ios": {
      "supportsTablet": false,
      "bundleIdentifier": "com.gabbaiassistant.app",
      "infoPlist": {
        "NSLocationWhenInUseUsageDescription": "This app needs your location to calculate accurate prayer times based on sunrise and sunset."
      }
    },
    "android": {
      "adaptiveIcon": {
        "foregroundImage": "./assets/adaptive-icon.png",
        "backgroundColor": "#1E3A8A"
      },
      "package": "com.gabbaiassistant.app",
      "permissions": [
        "ACCESS_FINE_LOCATION",
        "ACCESS_COARSE_LOCATION"
      ]
    },
    "web": {
      "bundler": "metro",
      "favicon": "./assets/favicon.png",
      "output": "static",
      "pwa": {
        "enabled": true,
        "name": "Gabbai Assistant",
        "shortName": "Gabbai",
        "description": "Assists Gabbai in assigning honors during prayer services",
        "themeColor": "#1E3A8A",
        "backgroundColor": "#F9FAFB",
        "display": "standalone",
        "startUrl": "/",
        "scope": "/",
        "icons": [
          {
            "src": "./assets/icon-192.png",
            "sizes": "192x192",
            "type": "image/png",
            "purpose": "any maskable"
          },
          {
            "src": "./assets/icon-512.png",
            "sizes": "512x512",
            "type": "image/png",
            "purpose": "any maskable"
          }
        ]
      }
    },
    "plugins": [
      "expo-router",
      "expo-font",
      "expo-location"
    ],
    "experiments": {
      "typedRoutes": true
    }
  }
}
```

### Font Configuration

**Hebrew Fonts** (stored in `assets/fonts/`):
- `NotoSansHebrew-Regular.ttf` (default)
- `NotoSerifHebrew-Regular.ttf`
- `TaameyFrankCLM-Medium.ttf`
- `Assistant-Regular.ttf`

**Font Loading** (`app/_layout.tsx`):
```typescript
import { useFonts } from 'expo-font';
import { SplashScreen } from 'expo-router';
import { useEffect } from 'react';

SplashScreen.preventAutoHideAsync();

export default function RootLayout() {
  const [fontsLoaded] = useFonts({
    'NotoSansHebrew': require('../assets/fonts/NotoSansHebrew-Regular.ttf'),
    'NotoSerifHebrew': require('../assets/fonts/NotoSerifHebrew-Regular.ttf'),
    'TaameyFrankCLM': require('../assets/fonts/TaameyFrankCLM-Medium.ttf'),
    'Assistant': require('../assets/fonts/Assistant-Regular.ttf'),
  });

  useEffect(() => {
    if (fontsLoaded) {
      SplashScreen.hideAsync();
    }
  }, [fontsLoaded]);

  if (!fontsLoaded) {
    return null;
  }

  return (
    // ... rest of layout
  );
}
```

**Font Licensing Notice**:
```
Hebrew fonts used under SIL Open Font License 1.1:
- Noto Sans Hebrew © Google
- Noto Serif Hebrew © Google
- Taamey Frank CLM © Culmus Project
- Assistant © Google
```

### EAS Build Configuration

**eas.json**:
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": {
        "buildType": "apk"
      }
    },
    "production": {
      "android": {
        "buildType": "apk"
      },
      "ios": {
        "buildType": "archive"
      }
    }
  }
}
```

**Build Commands**:
```bash
# Development build (for testing with Expo Go alternatives)
eas build --profile development --platform android

# Preview build (APK for direct distribution)
eas build --profile preview --platform android

# Production build
eas build --profile production --platform android

# Web PWA (local build, free)
npx expo export:web
```

**Note**: EAS free tier provides 30 builds/month, sufficient for side projects. For unlimited builds, set up local Android Studio and use `npx expo run:android`.

---

## Project Structure

```
gabbai-assistant/
  app/                          # Expo Router screens
    _layout.tsx                 # Root layout with fonts
    index.tsx                   # Main screen (honor list)
    honor/[id].tsx              # Full-screen honor display
    tribe.tsx                   # Tribe selection overlay
    settings.tsx                # Settings screen
    
  src/
    components/                 # Reusable UI components
      HonorCard.tsx
      ServiceSelector.tsx
      NotificationBanner.tsx
    
    core/                       # Business logic (pure TypeScript)
      zmanim/
        zmanimService.ts        # Zmanim calculations
        zmanimCache.ts          # Caching logic
      honors/
        honorsList.ts           # Complete honor definitions
        honorsLogic.ts          # Honor filtering/selection
      storage/
        storageService.ts       # Storage abstraction
        migrationService.ts     # Schema migrations
      session/
        sessionManager.ts       # Session and reset logic
    
    hooks/                      # Custom React hooks
      useZmanim.ts
      useHonors.ts
      useSettings.ts
    
    types/                      # TypeScript type definitions
      honors.ts
      settings.ts
      zmanim.ts
    
    constants/                  # App constants
      colors.ts
      honors.ts
    
    utils/                      # Utility functions
      storage.ts
      dateUtils.ts
      logger.ts
  
  assets/
    fonts/                      # Hebrew font files (.ttf)
    icons/                      # Custom SVGs
      tribes/
        hand-one.svg            # Kohen (1 finger)
        hand-two.svg            # Levi (2 fingers)
        hand-three.svg          # Yisrael (3 fingers)
    images/
      icon.png
      icon-192.png
      icon-512.png
      splash.png
  
  __tests__/                    # Jest unit tests
    core/
      zmanim.test.ts
      honors.test.ts
    components/
      HonorCard.test.tsx
  
  e2e/                          # Playwright E2E tests
    service-change.spec.ts
    assignment-reset.spec.ts
  
  app.json                      # Expo configuration
  eas.json                      # EAS build configuration
  package.json
  tsconfig.json
  jest.config.js
  playwright.config.ts
```

---

## Zmanim and Service Determination

### Design
- Use `@hebcal/zmanim` and `@hebcal/core` for halachic time calculations
- Local fallback computation for offline scenarios
- Inputs: Latitude, longitude, date, optional elevation
- Outputs: Key zmanim (misheyakir, chatzot, shkiah) and Hebrew date
- Hebrew date determines special days (Rosh Chodesh, fast days, etc.)
- Hebrew date calculation is independent of location

### Zmanim Service Implementation

**Zmanim Service** (`src/core/zmanim/zmanimService.ts`):
```typescript
import { Location, Zmanim } from '@hebcal/zmanim';
import { HDate, HebrewCalendar } from '@hebcal/core';

export interface ZmanimData {
  date: string; // ISO date
  misheyakir: Date;
  sunrise: Date;
  chatzot: Date;
  shkiah: Date;
  hebrewDate: {
    year: number;
    month: string;
    day: number;
    isRoshChodesh: boolean;
    isCholHaMoed: boolean;
    isFastDay: boolean;
    isAseretYimeiTeshuva: boolean;
  };
}

export async function calculateZmanim(
  latitude: number,
  longitude: number,
  date: Date = new Date()
): Promise<ZmanimData> {
  const location = new Location(
    latitude,
    longitude,
    false, // isIsrael
    'GMT', // Will be overridden by actual timezone
    undefined, // cityName
    'UTC', // countryCode
    undefined // geoid
  );

  const zmanim = new Zmanim(location, date, false);
  const hdate = new HDate(date);

  return {
    date: date.toISOString().split('T')[0],
    misheyakir: zmanim.misheyakir(),
    sunrise: zmanim.sunrise(),
    chatzot: zmanim.chatzot(),
    shkiah: zmanim.sunset(),
    hebrewDate: {
      year: hdate.getFullYear(),
      month: hdate.getMonthName(),
      day: hdate.getDate(),
      isRoshChodesh: hdate.isRoshChodesh(),
      isCholHaMoed: hdate.isCholHaMoed(),
      isFastDay: HebrewCalendar.isFastDay(hdate),
      isAseretYimeiTeshuva: hdate.isAseretYimeiTeshuva(),
    },
  };
}

export type Service = 'Shacharit' | 'Mincha' | 'Maariv' | 'Selichot';

export function getCurrentService(
  zmanim: ZmanimData,
  currentTime: Date = new Date()
): Service {
  const hour = currentTime.getHours();
  const misheyakirHour = zmanim.misheyakir.getHours();
  const chatzotHour = zmanim.chatzot.getHours();
  const shkiahHour = zmanim.shkiah.getHours();

  // Shacharit: 1 hour before misheyakir to chatzot
  if (hour >= misheyakirHour - 1 && hour < chatzotHour) {
    return 'Shacharit';
  }

  // Mincha: Chatzot to shkiah
  if (hour >= chatzotHour && hour < shkiahHour) {
    return 'Mincha';
  }

  // Maariv: Shkiah to 1 hour before misheyakir (next day)
  return 'Maariv';
}

export function getFallbackService(date: Date = new Date()): Service {
  const hours = date.getHours();
  
  // Fallback time ranges (when location unavailable)
  if (hours >= 4 && hours < 12) return 'Shacharit';
  if (hours >= 12 && hours < 18) return 'Mincha';
  return 'Maariv';
}
```

### Caching Implementation

**Zmanim Cache** (`src/core/zmanim/zmanimCache.ts`):
```typescript
import { getConfig, setConfig, removeConfig } from '../../utils/storage';
import { ZmanimData, calculateZmanim } from './zmanimService';

const CACHE_KEY = 'zmanim_cache';

interface CachedZmanim {
  date: string; // YYYY-MM-DD
  data: ZmanimData;
  timestamp: number;
}

export async function getCachedZmanim(): Promise<ZmanimData | null> {
  const cached = await getConfig<CachedZmanim>(CACHE_KEY);
  
  if (!cached) return null;

  const today = new Date().toISOString().split('T')[0];
  
  // Invalidate if date changed
  if (cached.date !== today) {
    await removeConfig(CACHE_KEY);
    return null;
  }

  return cached.data;
}

export async function cacheZmanim(data: ZmanimData): Promise<void> {
  const cached: CachedZmanim = {
    date: data.date,
    data,
    timestamp: Date.now(),
  };
  
  await setConfig(CACHE_KEY, cached);
}

export async function getOrCalculateZmanim(
  latitude: number,
  longitude: number,
  date: Date = new Date()
): Promise<ZmanimData> {
  // Try cache first
  const cached = await getCachedZmanim();
  if (cached) {
    return cached;
  }

  // Calculate and cache
  const zmanim = await calculateZmanim(latitude, longitude, date);
  await cacheZmanim(zmanim);
  
  return zmanim;
}

export async function invalidateCache(): Promise<void> {
  await removeConfig(CACHE_KEY);
}
```

### Location Handling
- GPS with explicit user consent via `expo-location`
- Manual coordinates as fallback
- Consent stored locally; user not prompted again unless revoked
- Manual location always available as alternative

### Service Change Notifications
- **Visual Style**: Non-blocking banner at top of screen
- **Content**: "Times have changed — now [Service] time"
- **Behavior**: 
  - Dismissible by user (swipe or tap X)
  - No sound or vibration
  - Remains visible until dismissed or user switches service
  - Does not block interaction with main UI
- **Trigger**: When time threshold passes while app is open

### Privacy
- Location and zmanim data never transmitted
- All computations local
- Settings stored in AsyncStorage (local only)

### Edge Cases
- Midnight transitions: Handled by checking date on app reopen
- Daylight saving time: JavaScript `Date` object handles automatically
- Invalid location: Fall back to approximate time ranges

---

## Session and Reset Semantics

### Session Definition
A session corresponds to a specific prayer service on a specific date (e.g., Shacharit on November 16, 2025).

### Reset Triggers
Sessions are reset when:
1. **App opens and date has changed** (e.g., opening app on new day)
2. **App opens and service has changed** (e.g., opening during Mincha when last used during Shacharit)
3. **User manually switches service** (via dropdown or in response to notification)
4. **User taps "Reset Assignments" button**

### Reset Behavior
- Clears all honor assignment checkmarks
- Does NOT affect Default Honors configuration
- Does NOT affect favorites
- Does NOT affect settings

### Implementation

**Session Manager** (`src/core/session/sessionManager.ts`):
```typescript
import { getConfig, setConfig } from '../../utils/storage';
import { Service } from '../zmanim/zmanimService';

interface SessionState {
  date: string; // YYYY-MM-DD
  service: Service;
  assignments: Record<string, boolean>; // honorId -> assigned
}

const SESSION_KEY = 'current_session';

export async function getCurrentSession(): Promise<SessionState | null> {
  return await getConfig<SessionState>(SESSION_KEY);
}

export async function saveSession(session: SessionState): Promise<void> {
  await setConfig(SESSION_KEY, session);
}

export async function shouldResetSession(
  currentDate: string,
  currentService: Service
): Promise<boolean> {
  const saved = await getCurrentSession();
  
  if (!saved) return false;
  
  // Reset if date or service changed
  return saved.date !== currentDate || saved.service !== currentService;
}

export async function resetSession(
  date: string,
  service: Service
): Promise<void> {
  const newSession: SessionState = {
    date,
    service,
    assignments: {},
  };
  
  await saveSession(newSession);
}

export async function assignHonor(honorId: string): Promise<void> {
  const session = await getCurrentSession();
  if (!session) return;
  
  session.assignments[honorId] = true;
  await saveSession(session);
}

export async function unassignHonor(honorId: string): Promise<void> {
  const session = await getCurrentSession();
  if (!session) return;
  
  delete session.assignments[honorId];
  await saveSession(session);
}
```

---

## Functional Requirements

### Services Supported
The app supports the following services (Ashkenazi customs only for version 1):
- **Shacharit**: Weekdays, including Mondays/Thursdays (Torah reading), Rosh Chodesh, Chol HaMoed, and fast days. When Selichot is integrated into Shacharit (i.e., fast days other than Tzom Gedaliah), include those honors in the list for Shacharit.
- **Mincha**: Weekdays, including fast days (e.g., Tisha B'Av).
- **Maariv**: Weekdays.
- **Future Services**: Selichot in Elul and Tishrei, and Yom Kippur Katan deferred to future version; architecture supports adding new services.

### Honors and Roles

The app maintains a **complete list** of all possible honors, categorized as follows, with an "Other" section for non-calendar events. All honors are displayed in English and Hebrew.

#### Aliyot (Torah Reading Honors)
- **Shacharit**:
  - Mondays/Thursdays: 3 aliyot (1st: Kohen, 2nd: Levi, 3rd: Yisrael)
  - Rosh Chodesh: 4 aliyot (1st: Kohen, 2nd: Levi, 3rd: Yisrael, 4th: Revi'i)
  - Chol HaMoed (Pesach/Sukkot): 4 aliyot (1st: Kohen, 2nd: Levi, 3rd: Yisrael, 4th: Revi'i)
  - Rosh Chodesh on Chanukah: 4 aliyot (Scroll 1: Chanukah - 3 aliyot: Kohen, Levi, Yisrael; Scroll 2: Rosh Chodesh - 1 aliyah: Revi'i)
- **Mincha**:
  - Fast days (e.g., Tisha B'Av): 3 aliyot (1st: Kohen, 2nd: Levi, 3rd: Shlishi/Maftir)
- **Maariv**: No Torah reading

#### Torah-Related Honors
- **Hagbah (Lifting the Torah)**: One per Torah scroll; two on Rosh Chodesh during Chanukah. When there are two, label as "Hagbah (1)" and "Hagbah (2)".
- **Gelilah (Dressing the Torah)**: One per Torah scroll; two on Rosh Chodesh during Chanukah. When there are two, label as "Gelilah (1)" and "Gelilah (2)".
- **Carrying Second Torah**: On Rosh Chodesh during Chanukah, one person carries the second Torah from Ark to Bima.
- **Torah Reading**: Assignable role for reading the Torah on days with Torah reading (Shacharit: Mondays/Thursdays, Rosh Chodesh, Chol HaMoed; Mincha: fast days).

#### Ark-Related Honors
- **Hotza'ah (Opening Ark and Taking Out Torah)**: One per service with Torah reading (including Mincha on fast days).
- **P'ticha (Opening the Ark)**:
  - **Selichot (fast days, excluding Tzom Gedaliah)**: 2 instances (P'ticha: Pizmon, P'ticha: Sh'ma Koleinu)
  - **Shacharit on fast days and Aseret Yimei Teshuva**: 2 instances (P'ticha: Shir Hama'alot, P'ticha: Avinu Malkeinu)
  - **Mincha on fast days**: 1 instance (P'ticha: Avinu Malkeinu)
  - Labels are fixed, not user-configurable in version 1.

#### Chazzan (Prayer Leader)
- **Shacharit**: One or split into:
  - Brachot
  - P'zukei D'zimra ("Mizmor Shir")
  - Shacharit proper ("Yishtabach")
  - End ("Ashrei")
  - Selichot (only on fast days outside of Elul and Tishrei)
- **Musaf**: One chazzan (included in Shacharit list on Rosh Chodesh and Chol HaMoed)
- **Mincha**: One chazzan
- **Maariv**: One chazzan

#### Gabbai Roles
- **Gabbai Sheini**: Assists Gabbai, assignable on days with Torah reading.

#### Rare Honors
- **Carrying the Torah**: Typically by chazzan on days using only a single Torah, assignable if chazzan is unable to carry the Torah.
- **Chazzan for Hallel**: On days with Hallel (e.g., Rosh Chodesh, Chanukah). (Rare because the chazzan for shacharit will typically continue into Hallel.)

#### Other Section
- **Preset List**: Contains non-calendar events (currently only Brit Milah)
- **User Custom Honors**: Deferred to future version
- **Brit Milah**:
  - Honors: Sandak, Kisei Eliyahu, Kvatter, Bracha (combined circumcision/naming, default), Split Brachot (Circumcision Bracha, Naming Bracha)
  - Applicable to any service (typically Shacharit, rarely Mincha)
  - Exclusions: Mohel not included (this will have been assigned in advance)

### Lists

- **Default Honors**: User-configured global subset of complete list, including favorites, customized to day and service. This is the primary list shown on the main screen.
- **Complete List**: All honors (aliyot, Torah-related, Ark-related, chazzan, gabbai sheini, rare, Other section) searchable and browsable.
- **Favorites**: User-curated subset of complete list, selected via star icon, automatically included in Default Honors.
- **Honors for the Day**: Determined by zmanim (using `@hebcal/zmanim` or local fallback) and service, drawn from Default Honors.

### Configuration

- **Default Honors**:
  - User-configurable subset of complete list
  - Global include/exclude from complete list based on user preference (e.g., exclude honors not needed or always assigned)
  - UI: Selection mechanism (e.g., checkboxes, toggles) in settings screen
  - Displayed on the main screen for the current service, customized to the day (e.g., Rosh Chodesh, fast days)
- **Favorites**:
  - Selected via star icon in complete list view
  - Automatically included in Default Honors
- **Persistence**:
  - Stored in AsyncStorage
  - Import/export via JSON blob (copy/paste), designed for backward compatibility
  - Older versions migrated via `migrateSettingsSchema()`

### Core User Flow

1. **Initialization**:
   - App starts with Default Honors list, customized to day (zmanim via `@hebcal/zmanim` or local fallback) and service
   - **Service Selection**:
     - **With Location Enabled**: Uses zmanim for:
       - Shacharit: 1 hour before misheyakir to chatzot
       - Mincha: Chatzot to shkiah
       - Maariv: Shkiah to 1 hour before misheyakir
     - **Without Location**: Fallback to default time ranges:
       - Shacharit: 4 AM to noon
       - Mincha: Noon to 6 PM
       - Maariv: 6 PM to 4 AM
     - Service changes trigger a non-blocking banner notification (e.g., "Times have changed — now Mincha time") that is dismissible
   - User can manually select another service or access complete list, favorites, or "Other" section

2. **Honor Assignment**:
   - User taps an honor from Default Honors
   - Honor displayed full-screen (English/Hebrew, large text, high-contrast) for non-verbal communication
   - Buttons to:
     - Mark "Assigned" (adds checkmark, removes from available honors for session)
     - Dismiss (returns to list without changes)

3. **Reset**:
   - "Reset Assignments" button on main screen clears all honor checkmarks for the session
   - Additional reset option in settings for manual clearing
   - Automatic reset when:
     - Opening app after date has changed
     - Opening app after service has changed
     - Switching to a new service (manually or via notification confirmation)

4. **Settings**:
   - Configure Default Honors, location (GPS or manual), font size, high-contrast mode
   - Import/export configurations as JSON blob

5. **Logs**: Local debugging logs (7-day retention), automatically pruned on app startup

### Tribe Selection Feature

- **Purpose**: Nonverbal visual cue for congregants to indicate Kohen, Levi, or Yisrael status; not stored or used for filtering honors.
- **Placement**: Separate, full-screen feature, accessible via a dedicated button on the main screen above the honor checklist.
- **UI**:
  - Full-screen display with three buttons:
    - Text: Kohen, Levi, Yisrael (English/Hebrew, bilingual)
    - Icon: Custom SVGs (`hand-one.svg`, `hand-two.svg`, `hand-three.svg`) depicting 1, 2, or 3 fingers
    - Selection: Single tap highlights button with gold background
  - Two action buttons:
    - **Clear**: Resets the selected tribe (removes gold highlight)
    - **Dismiss**: Returns to main screen
- **Usage**: 
  - Result displayed for Gabbai reference
  - No automatic filtering of honors
  - **Visual Indicator**: After dismissing, a small badge/indicator shows selected tribe on main screen for 1 minute, then automatically clears
  - This allows Gabbai to see the selection even if screen is momentarily dismissed before being returned

**Example Implementation** (`app/tribe.tsx`):
```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { useRouter } from 'expo-router';
import { useState, useEffect } from 'react';
import { MaterialIcons } from '@expo/vector-icons';

type Tribe = 'Kohen' | 'Levi' | 'Yisrael' | null;

export default function TribeScreen() {
  const router = useRouter();
  const [selected, setSelected] = useState<Tribe>(null);

  const selectTribe = (tribe: Tribe) => {
    setSelected(tribe);
  };

  const clear = () => {
    setSelected(null);
  };

  const dismiss = () => {
    // Store selection with timestamp for 1-minute indicator
    if (selected) {
      // TODO: Store in context/state for main screen indicator
    }
    router.back();
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Select Tribal Status</Text>
      <Text style={styles.titleHebrew}>בחר סטטוס שבטי</Text>
      
      <View style={styles.buttonContainer}>
        <Pressable
          style={[styles.tribeButton, selected === 'Kohen' && styles.selected]}
          onPress={() => selectTribe('Kohen')}
        >
          <Text style={styles.iconText}>☝️</Text>
          <Text style={styles.buttonText}>Kohen</Text>
          <Text style={styles.buttonTextHebrew}>כהן</Text>
        </Pressable>

        <Pressable
          style={[styles.tribeButton, selected === 'Levi' && styles.selected]}
          onPress={() => selectTribe('Levi')}
        >
          <Text style={styles.iconText}>✌️</Text>
          <Text style={styles.buttonText}>Levi</Text>
          <Text style={styles.buttonTextHebrew}>לוי</Text>
        </Pressable>

        <Pressable
          style={[styles.tribeButton, selected === 'Yisrael' && styles.selected]}
          onPress={() => selectTribe('Yisrael')}
        >
          <Text style={styles.iconText}>🤟</Text>
          <Text style={styles.buttonText}>Yisrael</Text>
          <Text style={styles.buttonTextHebrew}>ישראל</Text>
        </Pressable>
      </View>

      <View style={styles.actionContainer}>
        <Pressable style={styles.clearButton} onPress={clear}>
          <Text style={styles.actionText}>Clear</Text>
        </Pressable>
        
        <Pressable style={styles.dismissButton} onPress={dismiss}>
          <Text style={styles.actionText}>Dismiss</Text>
        </Pressable>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#F9FAFB',
    padding: 20,
    justifyContent: 'center',
  },
  title: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 8,
    color: '#1E3A8A',
  },
  titleHebrew: {
    fontSize: 24,
    fontWeight: 'bold',
    textAlign: 'center',
    marginBottom: 40,
    color: '#1E3A8A',
  },
  buttonContainer: {
    gap: 20,
    marginBottom: 40,
  },
  tribeButton: {
    backgroundColor: '#FFFFFF',
    borderWidth: 2,
    borderColor: '#3B82F6',
    borderRadius: 12,
    padding: 24,
    alignItems: 'center',
    minHeight: 120,
    justifyContent: 'center',
  },
  selected: {
    backgroundColor: '#D4A017',
    borderColor: '#D4A017',
  },
  iconText: {
    fontSize: 48,
    marginBottom: 12,
  },
  buttonText: {
    fontSize: 20,
    fontWeight: '600',
    color: '#1E3A8A',
    marginBottom: 4,
  },
  buttonTextHebrew: {
    fontSize: 20,
    fontWeight: '600',
    color: '#1E3A8A',
  },
  actionContainer: {
    flexDirection: 'row',
    gap: 12,
  },
  clearButton: {
    flex: 1,
    backgroundColor: '#FFFFFF',
    borderWidth: 2,
    borderColor: '#3B82F6',
    borderRadius: 8,
    padding: 16,
    alignItems: 'center',
  },
  dismissButton: {
    flex: 1,
    backgroundColor: '#3B82F6',
    borderRadius: 8,
    padding: 16,
    alignItems: 'center',
  },
  actionText: {
    fontSize: 18,
    fontWeight: '600',
    color: '#1E3A8A',
  },
});
```

### Full-Screen Honor Display

- **Layout**: English and Hebrew text stacked or side-by-side, chosen dynamically based on display shape and word length to maximize text size. Prefer stacking (Hebrew on top, English on bottom). If side-by-side (English on left, Hebrew on right) allows larger font size, use that layout instead.
- **Font**:
  - English: System-native stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`)
  - Hebrew: User-selectable via settings dropdown (Noto Sans Hebrew, Noto Serif Hebrew, Taamey Frank CLM, Assistant); size maximized without scrolling
- **Orientation**: Responsive, never locked. If "Prefer Landscape Orientation" enabled:
  - Native: Switch to landscape for full-screen honors (no lock)
  - PWA: Prompt user to rotate manually
- **Animations**: Minimal (e.g., 0.2s scale-up on tap), enabled by default. A settings toggle to disable animations is planned for future iterations but not required for version 1.
- **Contrast**: High-contrast (e.g., black text on white background)
- **Testing**: In-person UI testing will be needed to optimize layout, font size, and legibility

**Example Implementation** (`app/honor/[id].tsx`):
```typescript
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { useRouter, useLocalSearchParams } from 'expo-router';
import { useSettings } from '../../src/hooks/useSettings';

export default function HonorScreen() {
  const router = useRouter();
  const { id } = useLocalSearchParams();
  const { settings } = useSettings();
  
  // TODO: Fetch honor details from honors list by id
  const honor = {
    english: 'Kohen Aliyah',
    hebrew: 'עליה כהן',
  };

  const assign = () => {
    // TODO: Mark as assigned in session
    router.back();
  };

  const dismiss = () => {
    router.back();
  };

  const hebrewFontFamily = {
    'noto-sans': 'NotoSansHebrew',
    'noto-serif': 'NotoSerifHebrew',
    'taamey-frank': 'TaameyFrankCLM',
    'assistant': 'Assistant',
  }[settings.preferences.hebrewFont];

  return (
    <View style={styles.container}>
      <View style={styles.textContainer}>
        <Text style={[styles.hebrewText, { fontFamily: hebrewFontFamily }]}>
          {honor.hebrew}
        </Text>
        <Text style={styles.englishText}>
          {honor.english}
        </Text>
      </View>

      <View style={styles.buttonContainer}>
        <Pressable style={styles.assignButton} onPress={assign}>
          <Text style={styles.buttonText}>Assigned</Text>
        </Pressable>
        
        <Pressable style={styles.dismissButton} onPress={dismiss}>
          <Text style={styles.buttonText}>Dismiss</Text>
        </Pressable>
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#FFFFFF',
    padding: 20,
    justifyContent: 'space-between',
  },
  textContainer: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
  },
  hebrewText: {
    fontSize: 72,
    fontWeight: 'bold',
    color: '#000000',
    textAlign: 'center',
    marginBottom: 24,
  },
  englishText: {
    fontSize: 48,
    fontWeight: '600',
    color: '#000000',
    textAlign: 'center',
  },
  buttonContainer: {
    flexDirection: 'row',
    gap: 12,
  },
  assignButton: {
    flex: 1,
    backgroundColor: '#1E3A8A',
    borderRadius: 8,
    padding: 20,
    alignItems: 'center',
    minHeight: 64,
    justifyContent: 'center',
  },
  dismissButton: {
    flex: 1,
    backgroundColor: '#FFFFFF',
    borderWidth: 2,
    borderColor: '#1E3A8A',
    borderRadius: 8,
    padding: 20,
    alignItems: 'center',
    minHeight: 64,
    justifyContent: 'center',
  },
  buttonText: {
    fontSize: 20,
    fontWeight: '600',
    color: '#1E3A8A',
  },
});
```

### Accessibility

- **Color Palette**: Colorblind-friendly blue and gold scheme (e.g., #1E3A8A, #3B82F6, #D4A017)
- **Touch Targets**: Minimum 48x48 pixels per WCAG guidelines
- **Keyboard Navigation**: Supported for all interactive elements with gold focus states
- **Voice Input**: Not required (redundant with app's non-verbal purpose)
- **Font Configuration**:
  - English: System-native stack, non-configurable for version 1
  - Hebrew: Configurable via settings dropdown (Noto Sans Hebrew, Noto Serif Hebrew, Taamey Frank CLM, Assistant)
  - Font sizes for lists/navigation configurable (e.g., small, medium, large)
  - Full-screen honor display font size maximized, non-configurable
- **Other**: Screen reader support, high-contrast mode, large fonts for readability

### UI Preferences

- **Color Scheme**: Blue and gold (e.g., #1E3A8A, #3B82F6, #D4A017), colorblind-friendly
- **Typography**:
  - English: System-native stack
  - Hebrew: Configurable (Noto Sans Hebrew, Noto Serif Hebrew, Taamey Frank CLM, Assistant)
- **Button Styles**: Rounded rectangular, 48x48px minimum, blue backgrounds with gold text/icons for primary actions (e.g., Assign, Dismiss), lighter blue/gold outlines for secondary (e.g., navigation, settings), gold focus states, subtle animations (e.g., 0.2s scale-up)
- **Icons**:
  - General: @expo/vector-icons (Material Icons), 24x24 grid, accessible labels
  - Tribe Icons: Custom SVGs (`hand-one.svg`, `hand-two.svg`, `hand-three.svg`) for Kohen, Levi, Yisrael; stored in `assets/icons/tribes/`
- **Layout Aesthetics**: Clean, minimalistic with light gray/off-white backgrounds, white/light blue cards, subtle gold accents (e.g., borders, shadows), Jewish motifs (e.g., Star of David patterns)
- **Visual Hierarchy**: Prioritize full-screen honor display (large text), honor lists (medium text), settings/navigation (smaller text); blue headers, gold accents for active states
- **Branding**: No specific requirements; allow for future branding (e.g., logo, synagogue affiliation)
- **Language**: English-only UI for version 1 (bilingual honor display and tribe selection screens); future versions will support multilingual UI

### Analytics and Crash Reporting

- **Policy**: No remote analytics or telemetry; local-only logging (service changes, resets, errors) retained for 7 days
- **Log Rotation**: Automatic on app startup; delete entries older than 7 days
- **Crash Handling**: Catch unhandled errors globally, display "Something went wrong…" (English only for v1), log locally
- **Developer Mode**: Optional Sentry/Bugsnag with `USE_SENTRY` flag
- **Privacy Statement**:
  > Gabbai Assistant does not collect or transmit any personal or location data. Logs remain local and can be deleted at any time.

**Logger Implementation** (`src/utils/logger.ts`):
```typescript
import { getConfig, setConfig } from './storage';

interface LogEntry {
  timestamp: number;
  level: 'info' | 'warn' | 'error';
  message: string;
  data?: any;
}

const LOGS_KEY = 'app_logs';
const MAX_LOG_AGE_MS = 7 * 24 * 60 * 60 * 1000; // 7 days

export async function log(
  level: 'info' | 'warn' | 'error',
  message: string,
  data?: any
): Promise<void> {
  const logs = await getConfig<LogEntry[]>(LOGS_KEY) || [];
  
  logs.push({
    timestamp: Date.now(),
    level,
    message,
    data,
  });
  
  await setConfig(LOGS_KEY, logs);
}

export async function pruneLogs(): Promise<void> {
  const logs = await getConfig<LogEntry[]>(LOGS_KEY) || [];
  const cutoff = Date.now() - MAX_LOG_AGE_MS;
  
  const filtered = logs.filter(entry => entry.timestamp > cutoff);
  
  await setConfig(LOGS_KEY, filtered);
}

export async function getLogs(): Promise<LogEntry[]> {
  return await getConfig<LogEntry[]>(LOGS_KEY) || [];
}

export async function clearLogs(): Promise<void> {
  await setConfig(LOGS_KEY, []);
}

// Call on app startup
export async function initLogger(): Promise<void> {
  await pruneLogs();
  await log('info', 'App started');
}
```

---

## Testing Strategy

### Unit Tests (Jest)

**Configuration** (`jest.config.js`):
```javascript
module.exports = {
  preset: 'jest-expo',
  transformIgnorePatterns: [
    'node_modules/(?!((jest-)?react-native|@react-native(-community)?)|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg)',
  ],
  setupFilesAfterEnv: ['@testing-library/jest-native/extend-expect'],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    'app/**/*.{ts,tsx}',
    '!**/*.d.ts',
    '!**/node_modules/**',
  ],
  coverageThresholds: {
    global: {
      statements: 85,
      branches: 85,
      functions: 85,
      lines: 85,
    },
    './src/core/': {
      statements: 95,
      branches: 95,
      functions: 95,
      lines: 95,
    },
  },
};
```

**Coverage Goals**:
- Core logic (e.g., zmanim, session reset): ≥95%
- Feature logic (e.g., assignments, notifications): ≥85%
- UI components: ~70%
- **Overall: ≥85%**

**Test Examples**:
```typescript
// __tests__/core/zmanim.test.ts
import { getFallbackService } from '../../src/core/zmanim/zmanimService';

describe('Zmanim Service', () => {
  describe('getFallbackService', () => {
    it('returns Shacharit for morning hours', () => {
      const morningDate = new Date('2025-11-16T08:00:00');
      expect(getFallbackService(morningDate)).toBe('Shacharit');
    });

    it('returns Mincha for afternoon hours', () => {
      const afternoonDate = new Date('2025-11-16T14:00:00');
      expect(getFallbackService(afternoonDate)).toBe('Mincha');
    });

    it('returns Maariv for evening hours', () => {
      const eveningDate = new Date('2025-11-16T20:00:00');
      expect(getFallbackService(eveningDate)).toBe('Maariv');
    });
  });
});
```

### E2E Tests (Playwright)

**Configuration** (`playwright.config.ts`):
```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:8081',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],
  webServer: {
    command: 'npx expo start --web',
    url: 'http://localhost:8081',
    reuseExistingServer: !process.env.CI,
  },
});
```

**Critical E2E Paths** (100% coverage required):
1. Service change notification appears and is dismissible
2. Assignment creates checkmark and persists in session
3. Reset clears all assignments
4. Session resets on date/service change
5. Location update recalculates zmanim
6. Configuration export/import preserves settings
7. Offline mode works (cached zmanim, no network calls)

**Test Example**:
```typescript
// e2e/assignment-reset.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Assignment Reset', () => {
  test('should reset assignments when clicking reset button', async ({ page }) => {
    await page.goto('/');
    
    // Assign an honor
    await page.click('text=Kohen Aliyah');
    await page.click('text=Assigned');
    
    // Verify checkmark appears
    await expect(page.locator('[data-testid="honor-kohen-aliyah-check"]')).toBeVisible();
    
    // Click reset
    await page.click('text=Reset Assignments');
    
    // Verify checkmark removed
    await expect(page.locator('[data-testid="honor-kohen-aliyah-check"]')).not.toBeVisible();
  });
});
```

### Optional: Detox for Native E2E

For native-specific testing (gestures, native components), Detox can be added later. Focus on Playwright for web PWA in version 1.

### CI/CD

**GitHub Actions** (`.github/workflows/test.yml`):
```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run test -- --coverage
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
```

### Manual UI Testing

**Required for version 1**:
- Tribe selection accessibility (full-screen, button access above honor checklist)
- Full-screen honor display (layout/font optimization for legibility)
- In-person testing with actual users during prayer services

### Low-End Device Testing

Deferred unless performance issues (e.g., >1s response time, crashes on 2GB RAM devices) reported during beta testing. Use standard emulators and Chrome DevTools' device mode.

---

## Proof-of-Concept (POC)

Before full implementation, build a minimal POC to validate the Expo stack.

### POC Timeline
**2 days** (simplified scope)

### POC Requirements

**Day 1: Basic Setup**
1. Initialize Expo project with TypeScript
2. Set up Expo Router with basic screens:
   - `app/index.tsx` - Simple list of mock honors
   - `app/honor/[id].tsx` - Full-screen honor display (mock data)
   - `app/tribe.tsx` - Tribe selection with three buttons
3. Configure AsyncStorage and test persistence
4. Add one Hebrew font and verify rendering

**Day 2: Platform Testing**
5. Build web PWA (`npx expo export:web`)
6. Install PWA on mobile device and test offline
7. Build Android APK with EAS (`eas build --profile preview --platform android`)
8. Test APK on Android device
9. Verify storage works on both platforms
10. Verify Hebrew font renders correctly on both platforms

### Success Criteria
- ✅ PWA installs on mobile device (web)
- ✅ Android APK runs on device
- ✅ Same codebase, no platform-specific files needed
- ✅ Storage (AsyncStorage) persists on both platforms
- ✅ Hebrew fonts render correctly on both platforms
- ✅ Navigation works on both platforms
- ✅ Can be completed in 2 days

### POC Exclusions
- No location/GPS testing (deferred to main implementation)
- No `@hebcal/zmanim` testing (deferred to main implementation)
- No comprehensive UI (just basic proof screens)
- No testing framework setup (just manual validation)

**Note**: If POC fails or reveals significant issues, fall back to pure React web + extracted business logic approach.

---

## Glossary

- **Aliyah**: An honor to read or be called up for a portion of the Torah reading, assigned based on tribal affiliation (Kohen for 1st, Levi for 2nd, Yisrael for others).
- **Chazzan**: Prayer leader for a service.
- **Gabbai**: Person managing prayer service logistics and honor assignments.
- **Gabbai Sheini**: Assistant to the Gabbai, typically for Torah reading.
- **Gelilah**: Dressing the Torah after reading.
- **Hagbah**: Lifting the Torah after reading.
- **Hotza'ah**: Opening the Ark and taking out the Torah.
- **Kohen/Levi/Yisrael**: Jewish tribal affiliations; Kohen (priest) and Levi (Levite) have priority for specific aliyot; Yisrael is the general category.
- **P'ticha**: Opening the Ark for specific prayers. Labels like "Pizmon", "Shir Hama'alot", and "Avinu Malkeinu" indicate the specific prayer or moment when the Ark is opened.
- **Zmanim**: Halachic times (e.g., misheyakir, sunrise, chatzot, sunset) for determining service times.

---

## Notes for Future Iterations

- **Customs**: Version 1 is Ashkenazi-specific; add Sephardi/other customs via configuration
- **Multi-Location Support**: Implement saved locations and quick switching (schema already designed)
- **Selichot Expansion**: Include Selichot recited during Elul and Tishrei
- **Additional Services**: Support Yom Kippur Katan
- **User-Facing Customization**: Allow user-configurable honors/services
- **Custom Honors**: Allow users to add custom honors to "Other" section
- **Multilingual UI**: Expand beyond English to Hebrew and other languages
- **Branding**: Support logo or synagogue affiliation
- **Optional Features**: Consider opt-in remote crash reporting, print/export for honor lists
- **iOS Build**: If iOS users demand it, Apple Developer account ($99/year) required
- **Gestures**: React Native Gesture Handler can be added for follow-on project if needed

---

## Development Workflow

### Local Development
```bash
# Install dependencies
npm install

# Start development server (Expo Go)
npx expo start

# Start for web
npx expo start --web

# Start for Android
npx expo start --android

# Start for iOS (Mac only)
npx expo start --ios
```

### Building

**Web PWA** (local, free):
```bash
npx expo export:web
# Output in dist/ directory
# Deploy to any static hosting (Netlify, Vercel, GitHub Pages)
```

**Android APK** (EAS free tier):
```bash
# First time: configure EAS
eas build:configure

# Build APK
eas build --profile preview --platform android

# Download and distribute APK
```

**Local Android Build** (unlimited, free):
```bash
# Requires Android Studio installed
npx expo run:android
```

### Testing
```bash
# Unit tests
npm run test

# Unit tests with coverage
npm run test -- --coverage

# E2E tests (requires web server running)
npx playwright test

# E2E tests with UI
npx playwright test --ui
```

### Distribution

**Web PWA**:
- Deploy to GitHub Pages, Netlify, or Vercel
- Users install via browser "Add to Home Screen"

**Android**:
- Distribute APK directly via GitHub Releases, website, etc.
- Or publish to Google Play Store (optional, $25 one-time fee)

**iOS**:
- Requires Apple Developer account ($99/year)
- Distribute via TestFlight or App Store

---

## License and Attribution

**Project**: Open source (license TBD)

**Third-Party Licenses**:
- Expo: MIT License
- @hebcal/core, @hebcal/zmanim: GPL-2.0 (LGPL for linking)
- Hebrew Fonts: SIL Open Font License 1.1
- @expo/vector-icons: MIT License
- Custom tribe icons: MIT License

---

**End of Specification**
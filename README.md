# 💬 Flutter Chat Application ✨

## Overview
Flutter Chat Application is a real-time messaging mobile application built with Flutter and Supabase. The app demonstrates clean architecture using the **BLoC (Business Logic Component)** pattern, real-time database operations, and provides both private and group messaging capabilities with an intuitive WhatsApp-inspired interface.

## Design Prototype
The application follows a modern Material Design approach with a WhatsApp-inspired green color scheme. It features real-time message updates, user authentication, group creation, and smooth state transitions for a seamless messaging experience.

## Output
App Interface:

https://github.com/user-attachments/assets/9b6f88e6-56d6-4725-afa0-f346e23a0876

## Features ✨
- 🔐 **User Authentication**: Email/password sign-up, sign-in, and sign-out functionality
- 💬 **Private Messaging**: Real-time one-to-one chat with message persistence
- 👥 **Group Messaging**: Create groups, add members, and chat in real-time
- 📱 **User Management**: View user profiles and contact lists
- 🎨 **WhatsApp-Inspired UI**: Clean green theme with familiar messaging interface
- ⏰ **Message Timestamps**: Display message time in HH:MM format
- 👤 **User Avatars**: Display user initials as placeholder avatars
- 📋 **Tab Navigation**: Organized Contacts and Groups tabs
- 🔔 **Last Message Preview**: See recent messages in chat list
- 📝 **Message Input**: Intuitive text input with send button
- 🎯 **BLoC Pattern**: Clean separation of business logic from UI
- 🌐 **Stream Subscriptions**: Efficient real-time data synchronization
- 📦 **State Management**: Comprehensive state handling for all features

## Tech Stack 🛠️
- Flutter framework for cross-platform mobile development
- Dart programming language
- Supabase for backend, real-time database, and authentication
- BLoC pattern for state management
- PostgreSQL database (via Supabase)
- Material Design components for UI

## External Packages Used 📦
- `flutter_bloc: ^9.1.1` - BLoC state management implementation
- `supabase_flutter: ^2.10.3` - Backend, database, and authentication
- `flutter_screenutil: ^5.9.3` - Responsive UI design utilities
- `gap: ^3.0.1` - Simplified spacing between widgets
- `shared_preferences: ^2.5.3` - Local data persistence
- `stream: ^4.2.2` - Stream utilities and helpers
- `dart_mappable: ^4.6.1` - Data class generation and mapping
- `uuid: ^4.5.1` - Unique identifier generation
- `app_links: ^6.4.1` - Deep linking support

## Installation 🚀
1. Make sure you have Flutter SDK installed on your system. Check using `flutter --version` in your Terminal/CMD. If not installed, follow the instructions at https://flutter.dev/docs/get-started/install
2. Clone this repository:
```bash
git clone https://github.com/Camp-management/flutter-chat-application-elaf_rana_mohammed.git
```
3. Navigate to the project directory:
```bash
cd flutter-chat-application-elaf_rana_mohammed
```
4. Get dependencies:
```bash
flutter pub get
```
5. Run the application:
```bash
flutter run
```

## Folder Structure 📂
```
lib/
├── main.dart                            # Application entry point with Supabase config
├── features/                            # Feature-based architecture
│   ├── auth/                            # Authentication feature
│   │   ├── auth_bloc/                   # Auth state management
│   │   │   ├── auth_bloc.dart           # Auth BLoC logic
│   │   │   ├── auth_event.dart          # Auth events (SignIn, SignUp, SignOut)
│   │   │   └── auth_state.dart          # Auth states (Loading, Success, Failure)
│   │   └── screen/                      # Auth UI screens
│   │       ├── auth_gate.dart           # Auth routing logic
│   │       ├── sign_in_screen.dart      # Login screen
│   │       └── sign_up_screen.dart      # Registration screen
│   ├── chat/                            # Private messaging feature
│   │   ├── bloc/                        # Chat state management
│   │   │   ├── chat_bloc.dart           # Chat BLoC logic
│   │   │   ├── chat_event.dart          # Chat events (StartPrivateChat, SendMessage)
│   │   │   └── chat_state.dart          # Chat states (MessagesLoaded, ErrorMessage)
│   │   ├── screen/                      # Chat UI screens
│   │   │   └── chat_screen.dart         # Private chat interface
│   │   └── widget/                      # Chat UI components
│   │       ├── chat_body.dart           # Message display area
│   │       ├── chat_header_widget.dart  # Chat header with recipient info
│   │       ├── send_text_widget.dart    # Message input widget
│   │       └── users_list_screen.dart   # Contact list widget
│   ├── home/                            # Home and groups feature
│   │   ├── bloc/                        # Home state management
│   │   │   ├── home_bloc.dart           # Home BLoC logic
│   │   │   ├── home_event.dart          # Home events (CreateGroup, LoadGroups, etc.)
│   │   │   └── home_state.dart          # Home states (GroupsLoaded, GroupError, etc.)
│   │   ├── screen/                      # Home UI screens
│   │   │   └── home_screen.dart         # Main app screen with tabs
│   │   └── widget/                      # Home UI components
│   │       ├── chat_viewer_widget.dart  # Chat preview component
│   │       ├── create_group_sheet.dart  # Group creation bottom sheet
│   │       ├── group_chat_body.dart     # Group message display
│   │       ├── group_chat_screen.dart   # Group chat interface
│   │       └── groups_tab.dart          # Groups tab content
│   └── user_profile/                    # User profile feature
│       ├── bloc/                        # Profile state management
│       │   ├── user_profile_bloc.dart   # Profile BLoC logic
│       │   ├── user_profile_event.dart  # Profile events
│       │   └── user_profile_state.dart  # Profile states
│       ├── screen/                      # Profile UI screens
│       │   └── user_profile_screen.dart # User profile display
│       └── widget/                      # Profile UI components
│           └── info_column_widget.dart  # Profile info row widget
├── services/                            # Backend services layer
│   ├── auth_services.dart               # Authentication service (Supabase Auth)
│   └── chat_services/                   # Chat services (future expansion)
│       └── chat_services.dart           # Chat service skeleton
└── theme/                               # App theming and constants
    ├── app_color.dart                   # Color constants
    ├── app_sizes.dart                   # Size constants
    └── app_text.dart                    # Text style constants
```

## How It Works 🔍

### **BLoC Flow (Event → BLoC → State → UI)**

1. **User Action**: User sends a message, creates a group, or signs in
2. **Event Dispatch**: UI dispatches an event to the appropriate BLoC
3. **BLoC Processing**:
   - The BLoC receives the event
   - Processes business logic (authentication, message sending, etc.)
   - Calls service layer for Supabase operations
   - Creates new state with updated data
4. **State Emission**: BLoC emits the new state to the UI
5. **UI Update**: `BlocBuilder` listens to state changes and rebuilds widgets automatically
6. **Real-Time Sync**: Supabase streams push live updates back to BLoC

### **Key Components**

#### **Authentication System**
- **AuthBloc**: Manages user authentication state
  - Handles sign-up, sign-in, and sign-out events
  - Communicates with Supabase Auth API
  - Stores user session and auth state
- **AuthGate**: Routes users based on authentication status
- **AuthService**: Handles all Supabase authentication operations

#### **Private Messaging System**
- **ChatBloc**: Manages private chat state
  - Maintains message cache in memory
  - Subscribes to real-time message streams
  - Filters bi-directional messages between two users
  - Auto-scrolls to latest messages
- **ChatScreen**: Displays one-to-one conversations
- **SendTextWidget**: Message input interface

#### **Group Messaging System**
- **HomeBloc**: Manages group functionality
  - Handles group creation with member selection
  - Loads user's groups from database
  - Manages group message streams
  - Complex state for group creation bottom sheet
- **GroupChatScreen**: Group conversation interface
- **CreateGroupBottomSheet**: Group creation UI with user selection

#### **Database Structure (Supabase)**

**Tables:**
1. **users**
   - `id`: UUID (Primary Key)
   - `auth_id`: References Supabase Auth user
   - `username`: User email
   - `avatar_url`: Optional profile picture
   - `created_at`: Account creation timestamp

2. **messages**
   - `id`: UUID (Primary Key)
   - `sender_id`: Foreign Key to users
   - `reciever_id`: Foreign Key to users (nullable, for private chats)
   - `group_id`: Foreign Key to groups (nullable, for group chats)
   - `content`: Message text
   - `deleted_for_all`: Boolean flag for deletion
   - `created_at`: Message timestamp

3. **groups**
   - `id`: UUID (Primary Key)
   - `name`: Group name
   - `created_by`: User ID of creator
   - `created_at`: Group creation timestamp

4. **group_members**
   - `id`: UUID (Primary Key)
   - `goup_id`: Foreign Key to groups
   - `user_id`: Foreign Key to users
   - `joined_at`: Membership timestamp

#### **Real-Time Features**
- **Supabase Streams**: Live database change subscriptions
- **Message Streaming**: Instant message delivery using PostgreSQL LISTEN/NOTIFY
- **User List Updates**: Real-time contact list synchronization
- **Stream Subscriptions**: Managed in BLoCs, disposed properly

### **Application Flow**

#### **Sign-Up Flow:**
```
User enters email/password
    ↓
SignUpRequested event dispatched
    ↓
AuthBloc → AuthService → Supabase Auth
    ↓
User record created in 'users' table
    ↓
AuthSuccess state emitted
    ↓
AuthGate routes to HomeScreen
```

#### **Private Message Flow:**
```
User selects contact from list
    ↓
StartPrivateChat event with recipient ID
    ↓
ChatBloc queries messages (sender/receiver filter)
    ↓
Real-time stream subscription created
    ↓
MessagesLoaded state emitted
    ↓
UI displays chat history
    ↓
User types and sends message
    ↓
SendMessage event dispatched
    ↓
Message inserted to Supabase
    ↓
Stream automatically pushes update
    ↓
ChatBloc receives new message
    ↓
UI rebuilds with new message
```

#### **Group Creation Flow:**
```
User taps FAB on Groups tab
    ↓
OpenCreateGroupSheet event
    ↓
LoadCreateGroupUsers event
    ↓
HomeBloc loads all users
    ↓
CreateGroupSheetState emitted
    ↓
Bottom sheet opens with user list
    ↓
User selects members and enters name
    ↓
SubmitCreateGroup event
    ↓
Group record created in 'groups' table
    ↓
Group_members records created
    ↓
LoadMyGroups event triggered
    ↓
Groups list refreshes
```

## BLoC Pattern Explanation 🧠

### **Why BLoC?**
The BLoC pattern separates business logic from UI, making the code:
- **Testable**: Business logic can be unit tested independently
- **Reusable**: Same BLoC can be used across different screens
- **Maintainable**: Clear separation of concerns
- **Scalable**: Easy to add new features and events
- **Predictable**: State changes are traceable and debuggable

### **Event Flow Diagram**
```
User Interaction (Tap, Type, Swipe)
    ↓
Event Dispatched (SignInRequested, SendMessage, etc.)
    ↓
BLoC Receives Event
    ↓
BLoC Processes Business Logic
    ↓
Service Layer Called (AuthService, Supabase queries)
    ↓
Database Operation (Insert, Query, Update)
    ↓
BLoC Emits New State
    ↓
BlocBuilder Rebuilds Widget Tree
    ↓
UI Updates with New Data
    ↓
Real-Time Streams Push Updates (if applicable)
    ↓
BLoC Receives Stream Data
    ↓
Cycle Continues...
```

## Usage Examples 📝

### **Getting Started**
1. Open the app and create an account with email/password
2. After registration, you'll be taken to the home screen
3. See two tabs: **Contacts** and **Groups**

### **Private Messaging**
1. Navigate to the **Contacts** tab
2. View all registered users (except yourself)
3. Tap on a user to open private chat
4. Type your message in the text field at the bottom
5. Tap the send icon to deliver the message
6. Messages appear in real-time for both sender and receiver

### **Group Messaging**
1. Navigate to the **Groups** tab
2. Tap the floating action button (+) at the bottom right
3. Bottom sheet appears with user selection
4. Enter a group name in the text field
5. Check the boxes next to users you want to add
6. Tap "Create Group" button
7. Group appears in your groups list
8. Tap the group to open group chat
9. Send messages visible to all group members

### **User Profile**
1. Tap the profile icon in the app bar (top right)
2. View your email and account information
3. (Future: Edit profile, change password, upload avatar)

### **Sign Out**
1. Tap the logout icon in the app bar
2. You'll be returned to the sign-in screen

## Architecture Highlights 🏗️

### **Feature-Based Structure**
- Each feature (auth, chat, home, profile) is self-contained
- BLoC, screens, and widgets organized within features
- Services layer shared across features
- Theme constants centralized for consistency

### **State Management Strategy**
- **AuthBloc**: Authentication state across app
- **ChatBloc**: Private messaging state with caching
- **HomeBloc**: Group functionality and creation flow
- **UserProfileBloc**: User data and profile state

### **Real-Time Architecture**
- Supabase PostgreSQL with real-time capabilities
- Stream subscriptions managed in BLoCs
- Automatic UI updates on database changes
- Message cache prevents redundant queries

### **Error Handling**
- Try-catch blocks in all async operations
- Error states in BLoCs (AuthFailure, ErrorMessage, GroupError)
- User-friendly error messages displayed in UI
- Graceful fallbacks for network issues

### **UI/UX Design**
- **Color Scheme**: WhatsApp-inspired green theme
  - Primary Green: `#40744D` (Dark Green)
  - Secondary Green: `#DAE5DD` (Light Green background)
  - Message Sent: Green bubble
  - Message Received: White bubble
- **Typography**: Clean and readable text styles
- **Spacing**: Consistent use of Gap widget for spacing
- **Responsive**: flutter_screenutil for adaptive layouts
- **Icons**: Material icons for familiarity

## Database Schema 📊

### **Relationships**
```
users (1) ←→ (N) messages [sender]
users (1) ←→ (N) messages [receiver]
groups (1) ←→ (N) messages
groups (1) ←→ (N) group_members
users (1) ←→ (N) group_members
```

### **Queries Used**
- Fetch all users: `SELECT * FROM users WHERE auth_id != current_user`
- Fetch private messages: `SELECT * FROM messages WHERE (sender_id = A AND receiver_id = B) OR (sender_id = B AND receiver_id = A)`
- Fetch group messages: `SELECT * FROM messages WHERE group_id = X ORDER BY created_at`
- Fetch user's groups: `SELECT g.* FROM groups g JOIN group_members gm ON g.id = gm.group_id WHERE gm.user_id = Y`

### **Real-Time Subscriptions**
- Messages stream: `supabase.from('messages').stream()`
- Users stream: `supabase.from('users').stream()`
- Groups stream: `supabase.from('groups').stream()`

## Contributing 🤝
Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.

## Team Members 👥
- Elaf Abutaki
- Rana Al-Harbi
- Mohammed Saleh

### **Technical Implementation**
- ✅ Flutter project with clean architecture
- ✅ BLoC pattern (`flutter_bloc: ^9.1.1`)
- ✅ Supabase integration (`supabase_flutter: ^2.10.3`)
- ✅ Real-time database synchronization
- ✅ Feature-based folder structure
- ✅ Service layer abstraction
- ✅ Stream subscription management
- ✅ Error handling and loading states
- ✅ BlocProvider for dependency injection
- ✅ BlocBuilder for reactive UI

## License 📄
This project is created as part of a Flutter development course at Tuwaiq Academy.
@Tuwaiq Academy
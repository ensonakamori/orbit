# Orbit Learning Path - Complete Developer Onboarding

**Welcome to Orbit!** This guide will help you understand and contribute to Orbit, a revolutionary platform for spaced repetition learning.

**📅 Documentation Date:** November 19, 2025
**🔬 Tech Stack Research:** [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)
**📖 Project Homepage:** https://withorbit.com
**📚 Public Docs:** https://docs.withorbit.com

---

## 🎯 What is Orbit?

Orbit is an **experimental platform for publishing and engaging with small tasks repeatedly over time**. It's the technical foundation for the "[mnemonic medium](https://numinous.productions/ttft/)" - a way of augmenting texts so readers can remember key details effortlessly.

**Real-world example:** [Quantum Country](https://quantum.country) - a quantum computing textbook where readers naturally remember what they learn.

Think of it as:
- 🧠 **Anki**, but for the modern web and mobile
- 📱 **Cross-platform** (web, iOS, Android, desktop)
- ☁️ **Cloud-connected** with sync and notifications
- 📝 **Content-first** with markdown ingestion
- 🔌 **Embeddable** in any website via iframes/web components

---

## 🚀 Quick Start Paths

### Path 1: I want to start coding immediately! (1-2 days)
1. [GETTING_STARTED.md](./GETTING_STARTED.md) - Setup and run the project ⏱️ 30 min
2. [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) - Navigate the codebase ⏱️ 20 min
3. [CODE_TOURS.md](./CODE_TOURS.md) - Follow guided code walkthroughs ⏱️ 45 min
4. [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) - Make your first PR ⏱️ 1-2 hours

### Path 2: I want to understand the architecture first (2-3 days)
1. [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) - Current tech landscape ⏱️ 20 min
2. [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) - System design ⏱️ 45 min
3. [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md) - How data moves ⏱️ 30 min
4. [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) - Mobile app architecture ⏱️ 1 hour
5. [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) - Cloud services ⏱️ 45 min

### Path 3: I learn best by doing (3-5 days)
1. [GETTING_STARTED.md](./GETTING_STARTED.md) - Setup
2. [EXERCISES.md](./EXERCISES.md) - Hands-on challenges
3. [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - Common tasks cookbook
4. [CODE_TOURS.md](./CODE_TOURS.md) - Guided exploration
5. [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) - Contribute!

---

## 📚 Complete Documentation Index

### 🎓 Foundation (Start Here)

#### [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) ✅
**What's current vs. outdated in Nov 2025**
- All major technologies researched
- Version compatibility analysis
- Upgrade recommendations
- React 18 → 19, TypeScript 5.3 → 5.9, React Native 0.74 → 0.81
- ✅ **Status:** All patterns in this project are current and production-ready

#### [GETTING_STARTED.md](./GETTING_STARTED.md)
**Get the project running in 30 minutes**
- Prerequisites and installation
- Development environment setup
- Running the app, backend, and tests
- Common setup issues and solutions
- Your first successful build

#### [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
**The big picture - how everything fits together**
- System architecture diagrams
- Component relationships
- Technology decisions explained
- Event-sourcing and CQRS patterns
- Cross-platform strategy

#### [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
**Navigate the monorepo like a pro**
- Package organization and dependencies
- File naming conventions
- Where to find what you need
- Cross-platform file suffixes (`.native.ts`, `.web.ts`)
- Workspace structure

#### [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md)
**Deep dive into each technology**
- React & React Native patterns
- TypeScript best practices
- Expo SDK features
- Firebase integration
- Bun as package manager
- Testing with Jest

#### [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
**Follow the data from user input to storage**
- Complete request lifecycle
- Event sourcing explained
- State management patterns
- Sync mechanisms
- Offline-first architecture

---

### 🏗️ Architecture Deep Dives

#### [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md)
**Mobile app architecture for React developers**
- React vs React Native key differences
- Expo SDK 51 features used
- Navigation with Expo Router
- Platform-specific code patterns
- Performance optimization
- 🌉 **Bridge from React:** How web concepts translate to native

#### [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md)
**Firebase Cloud Functions and services**
- Firebase ecosystem overview
- Cloud Functions patterns
- Authentication flow
- Storage and database
- Pub/Sub messaging
- Email notifications
- BigQuery analytics

#### [STORAGE_SYSTEMS.md](./STORAGE_SYSTEMS.md)
**Multiple storage implementations**
- Store-shared abstractions
- File system storage (Node/React Native)
- IndexedDB storage (web)
- Storage sync mechanisms
- Data persistence patterns
- Migration strategies

#### [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md)
**How external systems connect**
- Web component embedding
- Markdown file ingestion
- Anki import functionality
- API client usage
- Firebase integration points

---

### 🛠️ Practical Guides

#### [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md)
**Code patterns used throughout the codebase**
- TypeScript patterns and idioms
- React hooks patterns
- Event sourcing patterns
- Error handling conventions
- Testing patterns
- File organization rules
- ✅ Current (Nov 2025) vs ⚠️ Outdated patterns

#### [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md)
**Cookbook for common tasks**
- Add a new task type
- Create a new package
- Add a new screen/route
- Implement a new scheduler
- Add Firebase function
- Configure environment variables
- Debug common issues

#### [CODE_TOURS.md](./CODE_TOURS.md)
**Guided walkthroughs of key features**
- 🚶 Tour 1: User reviews a task (end-to-end)
- 🚶 Tour 2: Markdown ingestion pipeline
- 🚶 Tour 3: Spaced repetition scheduler
- 🚶 Tour 4: Sync mechanism
- 🚶 Tour 5: Web component embedding
- Each tour with line-by-line code links

#### [DEVELOPMENT_WORKFLOW.md](./DEVELOPMENT_WORKFLOW.md)
**Day-to-day development practices**
- Git workflow and branching
- Running tests locally
- Using Storybook for UI development
- Firebase emulator usage
- Debugging techniques
- PR process and code review

---

### ✅ Quality & Reference

#### [TESTING_GUIDE.md](./TESTING_GUIDE.md)
**Comprehensive testing strategy**
- Jest configuration and usage
- Unit testing patterns
- Integration testing
- React Native testing
- Mocking Firebase
- Test coverage goals
- Testing event-sourced systems

#### [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md)
**Troubleshooting common issues**
- React Native debugger setup
- Firebase emulator debugging
- Common error messages
- Performance profiling
- Memory leak detection
- Build issues

#### [SECURITY_GUIDE.md](./SECURITY_GUIDE.md)
**Security considerations**
- Authentication and authorization
- Data privacy patterns
- Firestore security rules
- API security
- Secure storage of sensitive data
- GDPR and user data handling

#### [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)
**REST API reference**
- API endpoints overview
- Request/response formats
- Authentication headers
- Rate limiting
- Error responses
- API client usage examples

#### [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)
**Data models and schema**
- Core entities (Task, Event, etc.)
- Firestore collections structure
- Entity relationships
- Event types and payloads
- Type definitions walkthrough
- Schema evolution

---

### 🎯 Learning & Contributing

#### [EXERCISES.md](./EXERCISES.md)
**Hands-on challenges to build skills**
- Exercise 1: Build a simple task component
- Exercise 2: Implement a new event type
- Exercise 3: Add a storage adapter
- Exercise 4: Create a custom scheduler
- Exercise 5: Build a markdown plugin
- Solutions and explanations included

#### [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
**Your path to first PR**
- Good first issues
- Contribution guidelines
- Code style and linting
- Testing requirements
- Documentation standards
- PR template and review process

#### [FAQ.md](./FAQ.md)
**Frequently asked questions**
- Architecture decisions
- Technology choices
- Common confusions
- Troubleshooting
- Best practices

---

## 🧠 Key Concepts to Understand

### For React Developers

**🌉 Bridging from React to React Native:**
- `<div>` → `<View>`
- `<span>` → `<Text>`
- CSS → StyleSheet API
- onClick → onPress
- No DOM, no HTML
- Platform-specific APIs

**🌉 Bridging from REST to Event Sourcing:**
- CRUD → Events
- Direct updates → Event streams
- Single source of truth → Event log
- Current state → Derived from events
- Simpler mental model once you get it!

### Core Domain Concepts

**📝 Task:** The fundamental unit - a question, cloze deletion, or prompt to be reviewed

**📅 Component State:** Each task component has independent scheduling (e.g., each cloze deletion)

**⏰ Scheduler:** Algorithm that determines when tasks should be reviewed (spaced repetition)

**🔄 Event Sourcing:** All changes are events; current state is computed from event history

**💾 Store:** Abstraction over different storage backends (filesystem, IndexedDB, etc.)

**🎨 Provenance:** Metadata about where a task came from (URL, markdown file, etc.)

---

## 💡 Mental Models

### 🧠 **Orbit as a Learning Engine**

Think of Orbit as a **content-agnostic learning engine**:

```
[Content Sources]       [Orbit Core]          [User Interfaces]

Markdown files    →                     →    Mobile app
Web components    →    Event Store      →    Web app
Anki decks        →    + Schedulers     →    Email digests
APIs              →    + Sync           →    Embeds
```

### 🧠 **The Event Sourcing Mental Model**

**Traditional approach (what you might expect):**
```typescript
updateTask(taskId, { dueDate: tomorrow })  // Mutate database
```

**Event sourcing (what Orbit does):**
```typescript
applyEvent(TaskRescheduledEvent)  // Append to event log
getCurrentState(taskId)            // Compute from all events
```

**🎯 Remember:** Events are **facts** (past tense), not commands (future tense)
- ✅ "UserAnsweredTaskCorrectly"
- ❌ "UpdateTaskScore"

### 🧠 **The Monorepo Mental Model**

**📦 Packages are like Lego bricks:**

- **`core`**: The fundamental pieces (tasks, events, schedulers)
- **`ui`**: Visual Lego pieces (buttons, cards, components)
- **`app`**: The assembled mobile structure
- **`backend`**: The cloud infrastructure
- **`store-*`**: Different storage containers

Each package can be used independently or combined!

---

## 🎯 Learning Checkpoints

### Checkpoint 1: Environment Setup ✅
- [ ] Bun installed and working
- [ ] Repository cloned and dependencies installed
- [ ] All packages build successfully (`bun build`)
- [ ] Tests pass (`bun test`)
- [ ] Can run mobile app in Expo
- [ ] Firebase emulator running

**Time:** ~1 hour | **Guide:** [GETTING_STARTED.md](./GETTING_STARTED.md)

### Checkpoint 2: Codebase Navigation ✅
- [ ] Understand monorepo structure
- [ ] Know which package does what
- [ ] Can find relevant code quickly
- [ ] Understand platform-specific files (`.web.ts`, `.native.ts`)
- [ ] Familiar with key directories in each package

**Time:** ~30 min | **Guide:** [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)

### Checkpoint 3: Core Concepts ✅
- [ ] Understand what a Task is
- [ ] Grasp Event Sourcing basics
- [ ] Know how Schedulers work
- [ ] Understand the Store abstraction
- [ ] Can explain data flow from user action to storage

**Time:** ~2 hours | **Guides:** [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md), [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)

### Checkpoint 4: Technology Proficiency ✅
- [ ] Comfortable with TypeScript patterns used
- [ ] Understand React Native differences from React
- [ ] Know how Expo SDK features are used
- [ ] Familiar with Firebase integration
- [ ] Can write and run tests with Jest

**Time:** ~3 hours | **Guides:** [TECH_STACK_GUIDE.md](./TECH_STACK_GUIDE.md), [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md)

### Checkpoint 5: First Contribution ✅
- [ ] Completed at least one exercise
- [ ] Fixed a small bug or added a feature
- [ ] Written tests for your changes
- [ ] Created a pull request
- [ ] Participated in code review

**Time:** ~4-8 hours | **Guides:** [EXERCISES.md](./EXERCISES.md), [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)

---

## 🚦 Recommended Learning Order

### Week 1: Foundation
**Day 1-2:** Setup + Structure
- [GETTING_STARTED.md](./GETTING_STARTED.md)
- [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md)
- [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md)

**Day 3-4:** Architecture
- [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md)
- [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md)
- [DATABASE_SCHEMA.md](./DATABASE_SCHEMA.md)

**Day 5:** Deep Dive
- [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) OR
- [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md)
- (Choose based on your focus area)

### Week 2: Hands-On
**Day 1-2:** Code Tours
- [CODE_TOURS.md](./CODE_TOURS.md) - All tours
- Follow along in your IDE

**Day 3-4:** Exercises
- [EXERCISES.md](./EXERCISES.md) - Complete 2-3 exercises
- [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) - As reference

**Day 5:** First Contribution
- [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md)
- Pick a good first issue
- Create your first PR!

### Week 3+: Specialize
Choose your focus:
- **Mobile:** [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md), UI components
- **Backend:** [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md), Cloud Functions
- **Core:** [STORAGE_SYSTEMS.md](./STORAGE_SYSTEMS.md), Event sourcing
- **Integration:** [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md), Web components

---

## 🔍 Finding What You Need

### "I want to understand..."

| Topic | Document | Time |
|-------|----------|------|
| How to set up my dev environment | [GETTING_STARTED.md](./GETTING_STARTED.md) | 30m |
| The overall system architecture | [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) | 45m |
| How data flows through the system | [DATA_FLOW_GUIDE.md](./DATA_FLOW_GUIDE.md) | 30m |
| React Native specifics | [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) | 1h |
| Backend cloud services | [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) | 45m |
| Storage implementations | [STORAGE_SYSTEMS.md](./STORAGE_SYSTEMS.md) | 45m |
| Common code patterns | [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) | 1h |
| Testing strategy | [TESTING_GUIDE.md](./TESTING_GUIDE.md) | 1h |
| Security practices | [SECURITY_GUIDE.md](./SECURITY_GUIDE.md) | 45m |

### "I want to do..."

| Task | Document | Time |
|------|----------|------|
| Run the app locally | [GETTING_STARTED.md](./GETTING_STARTED.md) | 10m |
| Add a new task type | [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) | 2h |
| Create a new UI component | [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) + [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) | 1h |
| Add a Firebase function | [HOW_TO_GUIDE.md](./HOW_TO_GUIDE.md) + [BACKEND_ARCHITECTURE.md](./BACKEND_ARCHITECTURE.md) | 2h |
| Debug a failing test | [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) | 30m |
| Make my first contribution | [FIRST_CONTRIBUTIONS.md](./FIRST_CONTRIBUTIONS.md) | 4h |
| Practice with exercises | [EXERCISES.md](./EXERCISES.md) | 2-4h |

### "I'm stuck on..."

| Problem | Document | Solution Time |
|---------|----------|---------------|
| Build errors | [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) | 15-30m |
| Test failures | [TESTING_GUIDE.md](./TESTING_GUIDE.md) | 20m |
| Firebase emulator issues | [GETTING_STARTED.md](./GETTING_STARTED.md) + [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) | 20m |
| React Native errors | [REACT_NATIVE_GUIDE.md](./REACT_NATIVE_GUIDE.md) | 30m |
| Understanding a pattern | [PATTERNS_AND_CONVENTIONS.md](./PATTERNS_AND_CONVENTIONS.md) | 15m |
| General questions | [FAQ.md](./FAQ.md) | 5-10m |

---

## 📖 External Resources

### Official Documentation
- **React:** https://react.dev/
- **React Native:** https://reactnative.dev/
- **Expo:** https://docs.expo.dev/
- **TypeScript:** https://www.typescriptlang.org/docs/
- **Firebase:** https://firebase.google.com/docs
- **Bun:** https://bun.sh/docs

### Orbit-Specific
- **Orbit Homepage:** https://withorbit.com
- **Author Docs:** https://docs.withorbit.com
- **Quantum Country** (Example): https://quantum.country
- **Mnemonic Medium:** https://numinous.productions/ttft/
- **GitHub Issues:** https://github.com/andymatuschak/orbit/issues

### Learning Resources
- **React Native for Web Developers:** https://reactnative.dev/docs/intro-react-native-components
- **Event Sourcing:** https://martinfowler.com/eaaDev/EventSourcing.html
- **Spaced Repetition:** https://ncase.me/remember/
- **TypeScript Handbook:** https://www.typescriptlang.org/docs/handbook/intro.html

---

## 🎨 Visual Learning

### Architecture Diagrams
See [ARCHITECTURE_OVERVIEW.md](./ARCHITECTURE_OVERVIEW.md) for:
- System component diagram
- Data flow diagrams
- Event sourcing visualization
- Deployment architecture

### Code Tours with Arrows
See [CODE_TOURS.md](./CODE_TOURS.md) for:
- Step-by-step walkthroughs
- Annotated code flows
- Interactive explorations

---

## ⚠️ Important Notes

### About This Documentation

**✅ VERIFIED CURRENT (Nov 2025)**
- All technology versions researched as of November 19, 2025
- Patterns validated against current best practices
- Links to official current documentation

**📊 Status Indicators Used:**
- ✅ **CURRENT** - Pattern/approach is up-to-date
- ⚠️ **OUTDATED PATTERN** - Works but newer approaches exist
- 🚨 **DEPRECATED** - Should not be used in new code
- 🔍 **NEEDS VERIFICATION** - Requires deeper investigation
- ❓ **ASSUMPTION** - Based on inference, verify independently
- 🆕 **NEW IN 2025** - Recently introduced feature

### Uncertainty & Accuracy

This documentation strives for accuracy but:
- Some complex areas are marked with 🔍 **NEEDS VERIFICATION**
- Investigation paths are provided for unclear code
- When in doubt, refer to official documentation or ask the team
- Contributions to improve clarity are welcome!

### Getting Help

1. Check [FAQ.md](./FAQ.md) first
2. Review [DEBUGGING_GUIDE.md](./DEBUGGING_GUIDE.md) for common issues
3. Search GitHub issues: https://github.com/andymatuschak/orbit/issues
4. Ask in pull request discussions
5. Email Andy: andy@andymatuschak.org (for substantial contributions)

---

## 🎯 Your First Day Checklist

- [ ] Read this README completely (~20 minutes)
- [ ] Review [TECH_STACK_RESEARCH.md](./TECH_STACK_RESEARCH.md) (~15 minutes)
- [ ] Complete [GETTING_STARTED.md](./GETTING_STARTED.md) (~1 hour)
- [ ] Skim [PROJECT_STRUCTURE.md](./PROJECT_STRUCTURE.md) (~15 minutes)
- [ ] Pick a learning path above (Quick Start or Week 1)
- [ ] Join any communication channels (check main README)

**Total time:** ~2 hours to be productive!

---

## 🚀 Let's Get Started!

Choose your path and dive in. You've got this! 💪

**Recommended first stop:** [GETTING_STARTED.md](./GETTING_STARTED.md) →

---

**Document Status:** ✅ **COMPLETE**
**Last Updated:** November 19, 2025
**Maintained by:** Orbit Documentation Team
**Feedback:** Open an issue or PR on GitHub

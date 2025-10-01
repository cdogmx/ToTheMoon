# Unity 2D Endless Jumper Game - Project Backlog

**Project Overview:** A cross-platform (Android/iOS) 2D endless jumper game inspired by Doodle Jump with mobile controls, procedural generation, enemies, and monetization.

**Total Estimated Time:** 4-6 weeks part-time (20-30 hours/week)
**Unity Version:** 2023 LTS with 2D Core template
**Target Platforms:** Android (primary), iOS
**Skill Level:** Intermediate Unity knowledge assumed

## 🎯 Core Game Concept
- Player character starts at bottom of screen
- Platforms/hazards scroll downward (simulating upward climb)
- Mobile tilt controls for positioning
- Auto-jump on platform landing
- Fall off bottom = game over
- Score based on height climbed
- Procedural platform spawning with random X positions

---

## Phase 1: Project Setup & Foundation (Week 1, 2-3 days)
*Dependencies: None*
*Focus: Get Unity project running with basic scene and core systems*

- [ ] **Create New Unity Project**
  - [ ] Use Unity Hub to create new 2D Core project (Unity 2023 LTS)
  - [ ] Set up version control (Git) and initial commit
  - [ ] Configure project settings for mobile (Android/iOS build targets)
  - [ ] Time: 1-2 hours

- [ ] **Scene Setup & Camera Configuration**
  - [ ] Set up main game scene with orthographic camera
  - [ ] Configure camera to follow player vertically (simulate endless climb)
  - [ ] Set screen resolution to 1080x1920 (portrait mobile)
  - [ ] Add basic lighting setup
  - [ ] Time: 2-3 hours

- [ ] **Input System Setup**
  - [ ] Install and configure Input System package
  - [ ] Create input actions for mobile tilt controls
  - [ ] Set up accelerometer input for Android/iOS
  - [ ] Add touch fallback controls
  - [ ] Time: 2-4 hours

- [ ] **Basic Player Character**
  - [ ] Create player GameObject with SpriteRenderer
  - [ ] Add Rigidbody2D and BoxCollider2D
  - [ ] Basic movement script with horizontal velocity
  - [ ] Time: 2-3 hours
  - [ ] *Cursor Prompt: "Generate C# PlayerController with horizontal movement using Input System"*

- [ ] **Platform Spawning System**
  - [ ] Create platform prefab with BoxCollider2D
  - [ ] Basic platform spawning script (fixed positions first)
  - [ ] Platform movement (scroll downward)
  - [ ] Time: 3-4 hours

---

## Phase 2: Core Gameplay Prototype (Week 1-2, 4-5 days)
*Dependencies: Phase 1 complete*
*Focus: Make the basic jumping mechanic work with scoring*

- [ ] **Auto-Jump Mechanics**
  - [ ] Detect platform collisions with OnCollisionEnter2D
  - [ ] Implement upward velocity on landing
  - [ ] Prevent multiple jumps (only on platform contact)
  - [ ] Time: 2-3 hours
  - [ ] *Cursor Prompt: "Generate C# auto-jump logic for platformer with collision detection"*

- [ ] **Game Over Conditions**
  - [ ] Detect when player falls below screen bottom
  - [ ] Implement game over state and restart functionality
  - [ ] Add death animation/placeholder
  - [ ] Time: 2-3 hours

- [ ] **Scoring System**
  - [ ] Track height climbed (player Y position)
  - [ ] Display score UI (TextMeshPro)
  - [ ] Persist high score (PlayerPrefs)
  - [ ] Time: 2-3 hours
  - [ ] *Cursor Prompt: "Generate C# height-based scoring system with UI display"*

- [ ] **Procedural Platform Generation**
  - [ ] Random X position spawning within safe bounds
  - [ ] Ensure minimum safe landing distance between platforms
  - [ ] Platform pooling system to prevent GC spikes
  - [ ] Time: 4-6 hours
  - [ ] *Cursor Prompt: "Generate C# procedural platform spawner with object pooling"*

- [ ] **Basic Hazards**
  - [ ] Create spiky platform prefab
  - [ ] Collision detection = game over
  - [ ] Visual feedback (damage particles)
  - [ ] Time: 2-3 hours

- [ ] **MVP Testing & Balancing**
  - [ ] Test core loop: jump → land → jump → die
  - [ ] Balance jump height and platform spacing
  - [ ] Ensure mobile controls feel responsive
  - [ ] Time: 2-4 hours

---

## Phase 3: Advanced Features (Week 2-3, 5-7 days)
*Dependencies: Phase 2 complete*
*Focus: Add enemies, projectiles, and progression systems*

- [ ] **Enemy System**
  - [ ] Create enemy prefab with basic AI
  - [ ] Enemies spawn on random platforms
  - [ ] Simple patrol behavior or stationary
  - [ ] Time: 3-4 hours
  - [ ] *Cursor Prompt: "Generate C# enemy spawning system for platformer"*

- [ ] **Projectile System**
  - [ ] Create bullet prefab with Rigidbody2D
  - [ ] Enemies shoot downward at intervals
  - [ ] Bullet pooling for performance
  - [ ] Player collision = damage/death
  - [ ] Time: 4-6 hours
  - [ ] *Cursor Prompt: "Generate C# projectile system with object pooling and collision"*

- [ ] **Health/Damage System**
  - [ ] Add player health (3 hits system)
  - [ ] Visual health UI (hearts or bar)
  - [ ] Damage states and invincibility frames
  - [ ] Time: 2-3 hours

- [ ] **Progression & Difficulty Scaling**
  - [ ] Score-based "levels" (every 1000 points)
  - [ ] Increase scroll speed over time
  - [ ] Spawn more hazards/enemies at higher levels
  - [ ] Visual changes per level (background themes)
  - [ ] Time: 4-6 hours
  - [ ] *Cursor Prompt: "Generate C# difficulty progression system based on score"*

- [ ] **Level Themes & Visual Progression**
  - [ ] Background color changes per level
  - [ ] Platform sprite variations
  - [ ] Particle effects for level transitions
  - [ ] Time: 2-3 hours

---

## Phase 4: Polish & Monetization (Week 3-4, 4-5 days)
*Dependencies: Phase 3 complete*
*Focus: Add monetization, UI polish, and professional touches*

- [ ] **In-App Purchase Setup**
  - [ ] Install Unity IAP package
  - [ ] Configure IAP products (Shield, Block Buster)
  - [ ] Set up test purchases
  - [ ] Time: 3-4 hours

- [ ] **Power-Up System**
  - [ ] Shield power-up (5-10s invincibility)
  - [ ] Block Buster (destroys next 5 hazards)
  - [ ] Consumable inventory system
  - [ ] UI indicators for active power-ups
  - [ ] Time: 4-6 hours
  - [ ] *Cursor Prompt: "Generate C# power-up system with timed effects and inventory"*

- [ ] **Shop UI**
  - [ ] Create shop screen with IAP integration
  - [ ] Display power-up packs with pricing
  - [ ] Purchase confirmation dialogs
  - [ ] Inventory management UI
  - [ ] Time: 3-4 hours

- [ ] **Enhanced Audio**
  - [ ] Jump sound effects
  - [ ] Background music that changes with levels
  - [ ] Death/game over sounds
  - [ ] UI sound effects
  - [ ] Time: 2-3 hours

- [ ] **Visual Polish**
  - [ ] Particle effects for jumps/deaths
  - [ ] Screen shake on impacts
  - [ ] Smooth camera follow
  - [ ] Loading screen
  - [ ] Time: 3-4 hours

- [ ] **Game Over & Restart UI**
  - [ ] Final score display
  - [ ] High score tracking
  - [ ] Restart button
  - [ ] Shop access from game over
  - [ ] Time: 2-3 hours

---

## Phase 5: Testing & Publishing (Week 4-6, 3-4 days)
*Dependencies: Phase 4 complete*
*Focus: Cross-platform testing, optimization, and deployment*

- [ ] **Performance Optimization**
  - [ ] Implement proper object pooling for all entities
  - [ ] Profile and eliminate GC spikes
  - [ ] Optimize draw calls and batching
  - [ ] Mobile performance testing (target 60 FPS)
  - [ ] Time: 4-6 hours

- [ ] **Android Testing & Build**
  - [ ] Configure Android build settings
  - [ ] Test accelerometer controls on device
  - [ ] Test IAP on Google Play (internal testing)
  - [ ] Generate signed APK
  - [ ] Time: 4-6 hours

- [ ] **iOS Testing & Build**
  - [ ] Configure iOS build settings
  - [ ] Test on iOS device (if available)
  - [ ] Set up TestFlight for beta testing
  - [ ] Generate IPA for App Store
  - [ ] Time: 4-6 hours

- [ ] **Cross-Platform Compatibility**
  - [ ] Test different screen sizes/aspect ratios
  - [ ] Verify input works on various devices
  - [ ] Test performance across device tiers
  - [ ] Time: 2-4 hours

- [ ] **Final Polish & Bug Fixes**
  - [ ] Playtest full game loop multiple times
  - [ ] Fix any edge cases or bugs
  - [ ] Balance difficulty curve
  - [ ] Final UI/UX improvements
  - [ ] Time: 4-6 hours

- [ ] **Store Preparation**
  - [ ] Create app store listings and screenshots
  - [ ] Set up privacy policy and terms of service
  - [ ] Configure app icons and launch screens
  - [ ] Prepare store submission materials
  - [ ] Time: 2-4 hours

---

## 🎮 Weekly Milestones & Checkpoints

**Week 1 Checkpoint:** Basic jumping prototype working on PC
- [ ] Core mechanics implemented
- [ ] Can jump between platforms
- [ ] Game over on fall
- [ ] Basic scoring

**Week 2 Checkpoint:** Full mobile gameplay loop
- [ ] Mobile controls working
- [ ] Procedural generation
- [ ] Hazards implemented
- [ ] Core loop feels fun

**Week 3 Checkpoint:** Advanced features complete
- [ ] Enemies and projectiles
- [ ] Progression system
- [ ] Basic monetization setup

**Week 4 Checkpoint:** Polished game
- [ ] All power-ups working
- [ ] Shop UI functional
- [ ] Audio and particles
- [ ] Performance optimized

---

## 🛠️ Technical Implementation Tips

### Object Pooling (Critical for Performance)
```csharp
// Basic pool implementation
public class ObjectPool<T> where T : MonoBehaviour {
    private Queue<T> pool = new Queue<T>();
    // Implementation details...
}
```
*Cursor Prompt: "Generate C# generic object pool for Unity game objects"*

### Mobile Input Handling
```csharp
// Accelerometer with touch fallback
float tilt = Input.acceleration.x;
if (Mathf.Abs(tilt) < 0.1f && Input.touchCount > 0) {
    // Touch-based movement
}
```

### Platform Scrolling System
```csharp
// Move platforms down to simulate upward movement
transform.Translate(Vector3.down * scrollSpeed * Time.deltaTime);
```

---

## ⚠️ Common Pitfalls & Solutions

1. **Performance Issues**
   - **Problem:** GC spikes from instantiating/destroying objects
   - **Solution:** Implement object pooling from day one

2. **Mobile Input Lag**
   - **Problem:** Accelerometer input feels unresponsive
   - **Solution:** Use Input.gyro instead of Input.acceleration, add smoothing

3. **Platform Generation Gaps**
   - **Problem:** Impossible jumps due to random generation
   - **Solution:** Always ensure minimum safe landing distance

4. **IAP Testing Difficulties**
   - **Problem:** Can't test purchases during development
   - **Solution:** Use Unity's fake store for testing, set up internal app store testing

5. **Camera Jerkiness**
   - **Problem:** Player movement feels stuttery
   - **Solution:** Use FixedUpdate for physics, LateUpdate for camera follow

---

## 🚀 Success Metrics & Iteration Tips

**MVP Success Criteria:**
- Core jumping loop is engaging for 2+ minutes
- Mobile controls feel responsive
- No crashes or performance issues on target devices
- Basic monetization implemented

**Iteration Strategy:**
1. Get MVP working end-to-end first
2. Playtest frequently (aim for 10+ sessions per week)
3. Balance difficulty based on playtest data
4. Add features incrementally, test after each
5. Focus on mobile performance from the start

**Monetization Goals:**
- 5% conversion rate for initial power-up purchases
- Average revenue per user (ARPU) of $0.50
- Retention rate of 60% after 7 days

**Tools for Success:**
- Unity Profiler for performance monitoring
- Device testing on actual Android/iOS devices
- Google Analytics/Firebase for user behavior tracking
- Playtest with friends/family for feedback

---

*Remember: Start small, iterate fast. The key is getting a working prototype quickly, then polish based on playtesting feedback. Each phase builds on the previous one, so maintain clean, modular code throughout.*

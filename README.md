# Alumni–Student Network Platform

## Core Features
- QR-Based University Verification  
- Alumni-Led Communities  
- Community Chat & Polls  
- Alumni Referral System  
- Admin-Controlled Approval Workflow  

---

# 🔐 QR-Based Verification Flow

1. User registers (Student / Alumni).
2. Selects University.
3. Enters Student ID / Alumni ID.
4. System checks ID against pre-existing university records.
5. Admin reviews request.
6. Admin sends unique QR.
7. User scans QR.
8. User is verified ONLY IF:

```
autoMatchStatus == "matched" AND
adminDecision == "approved" AND
qrScanned == true
```

---

## Firestore Structure (Verification)

### alumni_master_ids (pre-existing IDs)
```
alumni_master_ids
  └── ALU12345
        - universityId: "UNI001"
        - name: "Rahul Sharma"
        - course: "B.Tech"
        - batch: "2018"
        - isActive: true
```

### verification_requests
```
verification_requests
  └── requestId
        - uid: "userUid"
        - enteredId: "ALU12345"
        - universityId: "UNI001"
        - autoMatchStatus: "matched" | "not_matched"
        - adminDecision: "pending" | "approved" | "rejected"
        - qrToken: "uniqueToken"
        - qrScanned: false
        - verified: false
        - createdAt: timestamp
```

### users
```
users
  └── uid
        - role: "student" | "alumni"
        - universityId: "UNI001"
        - verificationStatus: "pending" | "verified" | "rejected"
```

---

# 👥 Community System

Accessible via **Explore** tab.

---

## Alumni Sections
- Yours (Created by alumni)
- Joined
- All

## Student Sections
- Joined
- All

---

# Community Flow

1. Alumni creates community.
2. Community appears in "All".
3. Users tap **Join**.
4. Alumni can view members.
5. Alumni can **Kick** members.
6. Alumni can create **Polls**.
7. Both students and alumni can chat.

---

## Firestore Structure (Community)

### communities
```
communities
  └── communityId
        - name: "Google Referral Group"
        - description: "Referrals & discussions"
        - createdBy: "alumniUid"
        - creatorRole: "alumni"
        - universityId: "UNI001"
        - isActive: true
        - createdAt: timestamp
```

### community_members
```
communities/{communityId}/members
  └── uid
        - role: "student" | "alumni"
        - joinedAt: timestamp
        - status: "active"
```

### community_messages
```
communities/{communityId}/messages
  └── messageId
        - senderId: "uid"
        - text: "Hello everyone"
        - createdAt: timestamp
```

### community_polls
```
communities/{communityId}/polls
  └── pollId
        - question: "Are you open to referrals?"
        - options: ["Yes", "No"]
        - createdBy: "alumniUid"
        - createdAt: timestamp
```

### poll_votes
```
communities/{communityId}/polls/{pollId}/votes
  └── uid
        - selectedOption: "Yes"
```

---

# 🔎 Firestore Index Required

If you get:

FAILED_PRECONDITION: The query requires an index

Create composite index on:

Collection: communities  
Fields:
- createdBy (Ascending)
- isActive (Ascending)
- createdAt (Descending)

---

# 🚀 Alumni Extra Features (Optional)

- Mentorship Requests
- Referral Tracker
- AMA Sessions
- Event Hosting
- Career Guidance Rooms
- Resource Sharing
- Industry Q&A Threads

---

# Navigation

Bottom Navigation:
- Home  
- Explore (Community Screen)  
- Notifications  
- Profile  

---

# Tech Stack

- Firebase Auth  
- Firestore  
- Firebase Storage  
- Cloud Functions (QR validation logic)  

---

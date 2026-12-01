\# Giranak Use Cases (v5)



Status: Draft for team review

Date: 2026-11-26

Source of decisions: see `adr/0001-initial-decisions.md`



\## Actors

\- Guest, Resident, Provider, Community Admin, Super Admin

\- External: Paymob, FCM, AI Service, Email Service



\## Role Rules

\- Resident inherits Guest. Provider inherits Resident.

\- Roles are combinable. A user can be a Provider and a Community Admin at the same time.

\- Community Admin is scoped to a CommunityId. Super Admin is platform-wide.

\- A Community Admin cannot approve or reject their own business, or review a report against themselves. Such cases go to a Super Admin.

\- Guest can read only. Any write action redirects to Login.



\---



\## 1. Guest



| ID | Use Case | Notes |

|----|----------|-------|

| UC-GST-01 | Register | Account type (Resident or Provider), email verification, includes Check Banned Email |

| UC-GST-02 | Login | Email only in MVP, includes Check Banned Email |

| UC-GST-03 | Reset Password | |

| UC-GST-04 | Verify Email | |

| UC-GST-05 | Select Community | Manual or by location |

| UC-GST-06 | Browse Public Feed | Read only |

| UC-GST-07 | Sort/Filter Feed | Trending, New, Top, by post type |

| UC-GST-08 | View Post Details | With comments |

| UC-GST-09 | Search Business Directory | |

| UC-GST-10 | Browse Businesses by Category | |

| UC-GST-11 | View Business Profile | |

| UC-GST-12 | View Interactive Map | |

| UC-GST-13 | Filter Map by Categories | Multi-select |



\## 2. Resident (MVP)



\### Identity

| ID | Use Case | Notes |

|----|----------|-------|

| UC-RES-01 | Logout | |

| UC-RES-02 | Update Profile | |

| UC-RES-03 | Change Password | |

| UC-RES-04 | Manage Notification Preferences | |

| UC-RES-05 | Delete Account | Soft delete |

| UC-RES-06 | Change Community | |



\### Feed

| ID | Use Case | Notes |

|----|----------|-------|

| UC-RES-07 | Create Post | Includes Auto-Filter, text and image limits |

| UC-RES-08 | Create Anonymous Post | Identity hidden in UI, kept in DB |

| UC-RES-09 | Edit Own Post | "Edited" label, history saved, Auto-Filter re-run |

| UC-RES-10 | Delete Own Post | Soft delete |

| UC-RES-11 | Vote Post | Not on own post |

| UC-RES-12 | Save/Unsave Post | |

| UC-RES-13 | Follow Post | |

| UC-RES-14 | Add Comment | Normal or anonymous, includes Auto-Filter |

| UC-RES-15 | Reply to Comment | One level only |

| UC-RES-16 | Edit/Delete Own Comment | |

| UC-RES-17 | Vote Comment | |

| UC-RES-18 | Mark Best Comment | Post owner |

| UC-RES-19 | Report Content | Once per user per content |



\### Chat

| ID | Use Case | Notes |

|----|----------|-------|

| UC-RES-20 | Send Chat Request | To any Resident or Provider, one pending request per person, rate limited |

| UC-RES-21 | Accept Chat Request | |

| UC-RES-22 | Decline Chat Request | Cooldown before a new request |

| UC-RES-23 | Send Message | Includes Auto-Filter, blocked until accepted |

| UC-RES-24 | Send Image | Business-User chat only |

| UC-RES-25 | Edit/Delete Own Message | Like WhatsApp |

| UC-RES-26 | View Chats List / Requests Inbox | |

| UC-RES-27 | Mark Messages as Read | Read receipts and typing are real-time behavior |

| UC-RES-28 | Block/Unblock User | Blocked user cannot send again |



\### Directory and Notifications

| ID | Use Case | Notes |

|----|----------|-------|

| UC-RES-29 | Write Review \& Rating | Only after an accepted chat, one review per business |

| UC-RES-30 | Edit Own Review | |

| UC-RES-31 | Use AI Category Suggestion | User must confirm |

| UC-RES-32 | View Notifications | |



\## 3. Provider



\### Onboarding

| ID | Use Case | Notes |

|----|----------|-------|

| UC-PRV-01 | Submit Business Profile | Status: Pending. User works as Resident meanwhile |

| UC-PRV-02 | Upgrade Resident to Provider | Same application and approval flow |

| UC-PRV-03 | Reapply After Rejection | Includes Check Cooldown |

| UC-PRV-04 | View Application Status | Shows rejection reason |

| UC-PRV-26 | Submit Application to Another Community | New application, approved by that Community Admin |



\### Business Profile

| ID | Use Case | Notes |

|----|----------|-------|

| UC-PRV-05 | Manage Business Profile | Any edit of an Approved business needs re-approval |

| UC-PRV-06 | Manage Working Hours | |

| UC-PRV-07 | Manage Business Location | |

| UC-PRV-08 | Upload/Delete Business Images | Free: max 10, includes Check Plan Limit |

| UC-PRV-09 | Delete Business | Soft delete, visible to admins only |



\### Offers and Posts

| ID | Use Case | Notes |

|----|----------|-------|

| UC-PRV-10 | Create Offer | Free: max 3 active, includes Check Plan Limit |

| UC-PRV-11 | Edit/Delete Offer | |

| UC-PRV-12 | Create Provider Post | Includes Auto-Filter |

| UC-PRV-13 | Edit/Delete Own Provider Post | |



\### Chat and Reviews

| ID | Use Case | Notes |

|----|----------|-------|

| UC-PRV-14 | Accept Chat Request | |

| UC-PRV-15 | Decline Chat Request | |

| UC-PRV-16 | Manage Quick Replies | Max 10 |

| UC-PRV-17 | Send Quick Reply | |

| UC-PRV-18 | Reply to Review | |

| UC-PRV-19 | View Review Sentiment Summary | From AI |



\### Subscription (Premium)

| ID | Use Case | Notes |

|----|----------|-------|

| UC-PRV-20 | Subscribe to Premium | Monthly or yearly, Paymob checkout |

| UC-PRV-21 | View Subscription Status | |

| UC-PRV-22 | Cancel/Renew Subscription | No refunds in MVP |

| UC-PRV-23 | Manage Multiple Locations | Premium only |

| UC-PRV-24 | Set Custom URL | Premium only |

| UC-PRV-25 | Hide Excess Content on Expiry | System. Hides newest images above 10 and offers above 3, nothing deleted |



\## 4. Community Admin (scoped to own Community)



| ID | Use Case | Notes |

|----|----------|-------|

| UC-CAD-01 | View Pending Applications | |

| UC-CAD-02 | Approve Business | Not own business |

| UC-CAD-03 | Reject Business | Reason required, user notified |

| UC-CAD-04 | Re-approve Edited Business | |

| UC-CAD-05 | View/Restore Deleted Business | |

| UC-CAD-06 | View Reports Queue | |

| UC-CAD-07 | Review Report | Dismiss or take action |

| UC-CAD-08 | Delete Post/Comment | |

| UC-CAD-09 | Mute/Unmute User | Mute: read only |

| UC-CAD-10 | Request Ban | Sent to Super Admin |

| UC-CAD-11 | Reveal Anonymous Identity | Own community only, logged in Audit Log |

| UC-CAD-12 | View Audit Logs | Own community |

| UC-CAD-13 | Post Announcement | Pinned at top of Feed |

| UC-CAD-14 | View Community Counts | Basic counts only |



\## 5. Super Admin (platform-wide)



| ID | Use Case | Notes |

|----|----------|-------|

| UC-SAD-01 | All Community Admin actions on any community | |

| UC-SAD-02 | Approve Business with conflict of interest | |

| UC-SAD-03 | Ban/Unban User | Platform-wide, banned email cannot register again |

| UC-SAD-04 | Reveal Anonymous Identity | Any user, logged |

| UC-SAD-05 | Manage Locations | Governorate, City, District |

| UC-SAD-06 | Manage Communities | |

| UC-SAD-07 | Assign/Remove Community Admins | |

| UC-SAD-08 | Manage Filter Words and Strictness | One list for the whole platform |

| UC-SAD-09 | Manage Subscription Plans/Prices | Config |

| UC-SAD-10 | Manage Provider Categories | |

| UC-SAD-11 | View Platform Counts | |

| UC-SAD-12 | View Platform Audit Logs | |



\## 6. System, AI and External



| ID | Use Case | Actor | Notes |

|----|----------|-------|-------|

| UC-SYS-01 | Expire Subscription | Scheduled job | |

| UC-SYS-02 | Hide Excess Content on Expiry | System | Same as UC-PRV-25 |

| UC-SYS-03 | Send Notification | FCM | Push for all main events |

| UC-SYS-04 | Send Verification/Reset Email | Email Service | |

| UC-SYS-05 | Update Business Open/Closed Status | System | For the map |

| UC-SYS-06 | Check Banned Email | System | Include in Register and Login |

| UC-AI-01 | Suggest Category | AI Service | |

| UC-AI-02 | Analyze Review Sentiment | AI Service | |

| UC-AI-03 | Auto-Filter Content | AI Service | Include inside posts, comments, messages. Not standalone |

| UC-PAY-01 | Process Payment Webhook | Paymob | Verify signature and amount |

| UC-PAY-02 | Handle Failed Payment | Paymob | |



\## 7. Later (not in MVP)

\- Q\&A: Ask Question, Answer Question, Vote Answer, Mark Best Answer

\- Lost \& Found: Create Post, Mark as Resolved

\- Gamification: Points, Badges, Award

\- Refunds, Friends, Google Login, Advanced Analytics



\## 8. Open Items

\- Post limits (max text length, max images)

\- Cooldown duration after reject or decline

\- Final Module split (to be decided in the architecture meeting)


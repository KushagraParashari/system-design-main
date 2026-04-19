# 🔥 Incident Management

---

## 1. Simple Explanation

Incident management is the **structured process** for detecting, responding to, resolving, and learning from system failures. It turns chaotic fire-fighting into an organized, repeatable process.

```
THE LIFECYCLE:
  Detection → Triage → Response → Resolution → Postmortem → Prevention
  (5 min)     (5 min)  (ongoing)   (varies)    (48 hrs)     (ongoing)
```

---

## 2. Real-World Analogy

**Emergency room**: Patient arrives (detection). Triage nurse assesses severity (triage). Doctor assigned based on severity (incident commander). Treatment (response). Patient stabilized (resolution). Case review meeting (postmortem). Update protocols (prevention). Same structured process every time, regardless of the emergency.

---

## 3. Technical Deep Dive

### Incident Severity Levels

```
SEV1 / P1: Total outage or data loss
  → Revenue-critical service is DOWN
  → Security breach with data exposure
  → Response: ALL HANDS, incident commander, < 5 min
  → Example: payment processing completely unavailable

SEV2 / P2: Major degradation
  → Service partially degraded, significant user impact
  → Response: on-call team, < 15 min
  → Example: 20% of API requests returning 500

SEV3 / P3: Minor impact
  → Limited degradation, small user subset affected
  → Response: next business day
  → Example: one out of many dashboard widgets not loading

SEV4 / P4: Cosmetic / no impact
  → No user impact
  → Response: add to backlog
  → Example: non-critical log errors
```

### Incident Response Roles

```
INCIDENT COMMANDER (IC):
  → Owns the incident. Makes decisions.
  → Does NOT debug — coordinates others.
  → Communicates status to stakeholders.
  → Decides when to escalate or declare resolved.

TECHNICAL LEAD:
  → Leads debugging and resolution.
  → Implements fixes.
  → May delegate to specialists.

COMMUNICATIONS LEAD:
  → Updates status page, Slack channel.
  → Communicates with customers, management.
  → Posts regular cadence updates (every 30 min for P1).

SCRIBE:
  → Documents timeline of events.
  → Captures actions taken and decisions made.
  → This becomes the basis for the postmortem.
```

### Blameless Postmortem

```
TIMING: Within 48 hours of resolution
ATTENDEES: Everyone involved + stakeholders

TEMPLATE:
  1. SUMMARY:  One paragraph, what happened, impact duration
  2. TIMELINE: Minute-by-minute log of events
     10:15 Alert: error rate > 5%
     10:17 IC declared, war room opened
     10:22 Root cause identified: bad config deploy
     10:25 Config rollback initiated
     10:30 Service recovered
  3. ROOT CAUSE:  What actually broke and why
  4. IMPACT:      Users affected, revenue lost, data impact
  5. WHAT WENT WELL:  Detection was fast, runbook worked
  6. WHAT WENT POORLY: Config change had no review process
  7. ACTION ITEMS:     With owners and deadlines
     → [P1] Add config change review gate (Alice, by Feb 15)
     → [P2] Improve config rollback speed (Bob, by Feb 28)
  8. LESSONS LEARNED:  Knowledge to share broadly

KEY PRINCIPLE: BLAMELESS
  "The deploy script failed" → good
  "Alice broke production" → bad
  Focus on SYSTEMS, not individuals.
```

---

## 4. Real Systems

| Company | Process |
|---------|---------|
| **Google** | Blameless postmortems mandatory for all P1/P2. Published internally for org-wide learning. |
| **Etsy** | Pioneered blameless postmortems. "Just Culture" — learn from failures, don't punish. |
| **PagerDuty** | Open-sourced their incident response documentation and processes. |
| **Atlassian** | Incident management built into Opsgenie + Statuspage workflow. |
| **GitLab** | Public postmortems (transparent with customers). 2017 DB deletion postmortem is legendary. |

---

## 5. Practical Code

```javascript
// Incident lifecycle automation
class IncidentManager {
  constructor() {
    this.incidents = [];
  }

  declare(severity, title, reporter) {
    const incident = {
      id: `INC-${Date.now()}`,
      severity,
      title,
      reporter,
      status: 'DECLARED',
      timeline: [{ time: new Date(), event: `Incident declared by ${reporter}` }],
      declaredAt: new Date(),
    };
    this.incidents.push(incident);

    // Auto-actions based on severity
    if (severity <= 2) {
      this.createWarRoom(incident);
      this.pageOnCall(incident);
      this.updateStatusPage(incident, 'investigating');
    }
    return incident;
  }

  addTimelineEntry(incidentId, event) {
    const incident = this.incidents.find(i => i.id === incidentId);
    incident.timeline.push({ time: new Date(), event });
  }

  resolve(incidentId, rootCause) {
    const incident = this.incidents.find(i => i.id === incidentId);
    incident.status = 'RESOLVED';
    incident.resolvedAt = new Date();
    incident.rootCause = rootCause;
    incident.ttd = incident.timeline[1]?.time - incident.declaredAt; // Time to detect
    incident.ttr = incident.resolvedAt - incident.declaredAt;        // Time to resolve
    
    this.addTimelineEntry(incidentId, `Resolved: ${rootCause}`);
    this.updateStatusPage(incident, 'resolved');
    this.schedulePostmortem(incident);

    console.log(`Incident ${incidentId} resolved. TTR: ${(incident.ttr/60000).toFixed(1)} minutes`);
  }

  schedulePostmortem(incident) {
    if (incident.severity <= 2) {
      console.log(`📝 Postmortem due within 48 hours for ${incident.id}`);
    }
  }

  async createWarRoom(incident) { /* Create Slack channel */ }
  async pageOnCall(incident) { /* PagerDuty integration */ }
  async updateStatusPage(incident, status) { /* Statuspage.io */ }
}
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Blame individuals in postmortems | People hide mistakes → less learning | Blameless culture: "the system allowed this failure" |
| No defined severity levels | Everything is treated the same → either over-react or under-react | Clear P1-P4 definitions with response expectations |
| IC also debugs the issue | IC gets tunnel-visioned, loses coordination | IC coordinates and communicates only |
| No postmortem for P2 incidents | Same root cause hits again as P1 | Postmortem for ALL P1 and P2 incidents, within 48 hours |
| Action items with no deadlines/owners | "We should fix this" → never fixed | Every action item: owner + deadline + priority |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Severity: P1 (all-hands) → P2 (team) → P3 (next day) │
│  Roles: IC (coordinate) + Tech Lead (debug) + Comms     │
│  Postmortem: within 48 hrs, BLAMELESS, action items      │
│  Metrics: TTD (time to detect), TTR (time to resolve)   │
│  Every postmortem → action items with owners + deadlines │
│  Focus on SYSTEMS that failed, not people who failed     │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. During a P1 incident, who should be debugging the issue — the Incident Commander or the Technical Lead? Why?

2. What makes a postmortem "blameless"? Give an example of a blameful vs blameless root cause statement.

3. Your team averages 120 minutes TTR for P1 incidents. What are 3 specific ways to reduce this?

---

## 9. Answer Key

1. **Technical Lead debugs**. IC coordinates, communicates updates, makes escalation decisions. If IC debugs, they lose situational awareness — nobody is communicating status, nobody is coordinating between teams. IC's job: "What's the impact? Who's working on it? Do we need more help? When's the next update?"

2. **Blameless means** focusing on systemic failures, not individual mistakes. **Blameful**: "Alice pushed a bad config change that took down production." **Blameless**: "A config change was deployed without automated validation. The deployment pipeline lacks a canary step for config changes." Same facts, different framing. Blameless leads to better systems; blameful leads to people hiding mistakes.

3. **Reduce TTR**: (a) Improve detection: better alerts → faster TTD → earlier start on resolution. (b) Runbooks: pre-written, tested response procedures for common failures → skip diagnosis, go straight to fix. (c) Automated remediation: auto-rollback on error rate spike → sub-minute resolution for deployment issues. (d) Faster communication: auto-create war room + page relevant specialists. (e) Pre-built dashboards: linked from alert → immediate visibility into system state.

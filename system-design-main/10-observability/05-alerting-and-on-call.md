# 🚨 Alerting & On-Call

---

## 1. Simple Explanation

Alerting notifies engineers when something goes wrong. On-call ensures someone is available 24/7 to respond. Done well, alerts catch problems early. Done poorly, alert fatigue causes engineers to ignore everything.

```
GOOD ALERT:  "Error budget burning at 14x rate — will exhaust SLO in 2 hours"
BAD ALERT:   "CPU is at 75%" — So what? Is anything actually broken?
```

---

## 2. Real-World Analogy

**Smoke detector**: One that goes off every time you cook toast → you disable it (alert fatigue). One that only goes off for real fires → you take it seriously. Goal: zero false alarms, zero missed fires.

---

## 3. Technical Deep Dive

### Alert Design Principles

```
1. ALERT ON SYMPTOMS, NOT CAUSES
   Bad:  "CPU > 80%"              → CPU might be fine at 80%
   Good: "Error rate > 1%"         → users are affected

2. EVERY ALERT MUST BE ACTIONABLE
   If responder can't DO something → it's noise

3. SEVERITY LEVELS:
   P1/PAGE:   Revenue impact, respond in 5 min
   P2/ALERT:  Degraded, respond in 30 min
   P3/TICKET: Fix during business hours
```

### SLO-Based Alerting (Burn Rate)

```
SLO: 99.9% availability (budget: 43.2 min/month)

BURN RATE = actual error rate / acceptable error rate

  Normal: 1.0x → on track to use full budget in 30 days
  High:   6.0x → exhausts in 5 days → P2 alert
  Critical: 14.4x → exhausts in 2 days → P1 page

MULTI-WINDOW (reduces false alarms):
  Alert only if burn rate is high in BOTH:
  - Short window (5 min): catches acute spikes
  - Long window (1 hour): confirms it's sustained
```

### On-Call Structure

```
PRIMARY:   First responder, < 5 min response for P1
SECONDARY: Backup, escalated if primary doesn't respond in 15 min
ROTATION:  Weekly, handoff during business hours
TARGET:    < 2 pages per 12-hour shift
ESCALATION: 5 min → primary → 15 min → secondary → 30 min → manager
```

---

## 4. Real Systems

| Company | Approach |
|---------|----------|
| **Google** | SLO-based burn rate alerts. Target: <2 events per shift. |
| **Netflix** | Auto-remediation for common issues before paging humans |
| **Slack** | Every alert has a runbook link. Teams own their alerts. |

---

## 5. Practical Code

```javascript
class BurnRateAlert {
  constructor(sloTarget) {
    this.errorBudget = 1 - sloTarget;
  }

  evaluate(shortWindowErrorRate, longWindowErrorRate) {
    const shortBurn = shortWindowErrorRate / this.errorBudget;
    const longBurn = longWindowErrorRate / this.errorBudget;

    if (shortBurn > 14.4 && longBurn > 14.4)
      return { severity: 'P1', action: 'PAGE', message: `Critical: ${shortBurn.toFixed(1)}x burn` };
    if (shortBurn > 6 && longBurn > 6)
      return { severity: 'P2', action: 'ALERT', message: `High: ${shortBurn.toFixed(1)}x burn` };
    if (shortBurn > 2 && longBurn > 2)
      return { severity: 'P3', action: 'TICKET', message: `Elevated: ${shortBurn.toFixed(1)}x burn` };
    return { severity: 'NONE', action: 'LOG' };
  }
}

const sloAlert = new BurnRateAlert(0.999);
console.log(sloAlert.evaluate(0.015, 0.012)); // P1 page
```

---

## 6. Common Mistakes

| Mistake | Why It's Wrong | Better Approach |
|---------|---------------|-----------------|
| Alerting on CPU/memory | High CPU ≠ user impact | Alert on error rate, latency, success rate |
| No runbook on alerts | 3 AM page → engineer lost | Every alert MUST link to a runbook |
| Too many P1 alerts | Everything critical = nothing critical | Reserve P1 for revenue-impacting outages |
| Single on-call, no backup | On-call sick → no response | Always primary + secondary rotation |
| Never tuning alerts | Noisy alerts accumulate | Monthly review: kill noise, add gaps |

---

## 7. Quick Summary

```
┌────────────────────────────────────────────────────────┐
│  Alert on symptoms (error rate), not causes (CPU)       │
│  SLO-based burn rate > simple thresholds                │
│  Multi-window: short + long reduces false alarms        │
│  Every alert needs: severity + runbook URL               │
│  On-call: primary + backup, weekly rotation              │
│  Target: < 2 pages per shift                            │
└────────────────────────────────────────────────────────┘
```

---

## 8. Quiz Questions

1. Your team gets 40 pages per week. Engineers are burned out and ignoring alerts. How do you fix this?

2. Why is "alert on symptoms, not causes" better? Give an example of false positive AND missed outage from cause-based alerting.

3. What is multi-window burn rate alerting and why is it better than simple threshold alerts?

---

## 9. Answer Key

1. **Fix alert fatigue**: Audit all 40 alerts — categorize actionable vs noise. Delete/snooze non-actionable (~70% are noise). Convert low-severity to tickets. Add auto-remediation for common issues. Target: <5 pages/week.

2. **Cause-based problems**: False positive: CPU at 85% triggers page → all requests succeeding → wasted time. Missed outage: CPU at 30% but connection pool exhausted → 100% failures → no CPU alert fires. Symptom-based (error rate > 1%) catches both.

3. **Multi-window**: Uses short (5 min) + long (1 hour) windows. A 1-minute spike shows high in short but LOW in long → no alert (self-resolving). Sustained issues show high in BOTH → alert fires. Reduces false alarms from transient spikes.

# 📝 Code Review Guide

Our goal: **Ship working code fast, improve through iteration**

## 🏃‍♂️ Why Speed Matters
- **Your teammate is probably blocked** waiting for your review or merge
- **Real code beats AI code** - We'd rather ship your OK code than perfect AI-generated code. You learn, improve, and own it.
- **5% better each time** - Focus on small improvements, not perfection

---

## 🚀 For PR Authors

### Before You Submit
- **Test your changes** - Make sure it works locally
- **Keep PRs small** - Max 200 lines. If bigger, break into multiple PRs
- **Use our PR template** (will auto-populate)

### PR Template
```markdown
## Description
Brief description of what this PR does

## How to Test
1. Go to [Vercel preview URL will be posted by bot]
2. Steps to test the feature:
   - 
   - 

## Screenshots/Images
[Add any relevant visuals]
```

### After You Submit
- **Respond quickly** - Ideally within 24 hrs
- **Address feedback** - If small changes suggested, make them
- **Create follow-ups** - For bigger improvements, make a new PR after this merges

---

## 👀 For Reviewers

### The Golden Rule
**Start with something positive** - even just "Nice work on the styling!" helps team morale.

### What to Review
1. **Test the deployment** - Use the Vercel preview link
2. **Check functionality** - Does it work as described?
3. **Read the code** - Even if you're not an expert in that area
4. **Test the user flow** - Click around, try to break it

### Review Examples

**✅ Good Review Comments:**

Example 1:
```
Nice work on the validation! 
Suggestion: Could we add a loading state while the form submits?
```

Example 2:

```
This works great! The error handling is solid.
Small thing: Maybe we could extract this logic into a helper function in a follow-up PR?
```

**❌ Avoid These:**

Example 1:

```
This is wrong. Use useCallback instead.
```

Example 2:

```
Bad variable names. Fix before merging.
```

### When to Block (Request Changes)
**Only block if:**
- **Breaks existing functionality**
- **Doesn't work as described**
- **Major security issue**

**Don't block for:**
- Code style preferences
- "There's a better way" suggestions
- Missing comments or documentation
- Minor improvements

### The Process
1. **Review within 24 hours** - Fast cycle times keep everyone unblocked
2. **Everyone reviews** - not just the leads
3. **One approval** required to merge
4. **Suggest improvements** for follow-up PRs
5. **Keep it moving** - don't let perfect be the enemy of good

### Cycle Time Goal
**24 hours max** from PR submission to merge. This means:
- Authors: Submit working, tested code
- Reviewers: Prioritize reviews over new work
- Everyone: Respond quickly to feedback

---

## 🎯 Remember

- **Speed matters** - Your teammate might be blocked waiting for your review
- **Learning happens** - Reviewing code teaches you as much as writing it
- **Iteration is key** - We improve through shipping, not through endless polish

---

## 📚 Further Reading

- **How to Give Great Code Reviews**: https://mtlynch.io/human-code-reviews-1/
- **Code Review Best Practices**: https://mtlynch.io/human-code-reviews-2/
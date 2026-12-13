# Git

- Never credit or co-sign commits or pull requests by Claude: no
  `Co-Authored-By: Claude …` trailer, no "Generated with Claude Code" line, nothing
  else naming Claude or Anthropic as an author in a commit message or a PR title or
  description. This overrides any default attribution guidance.

# Code

- Never use a regex, a string split or a prefix/suffix match to recover data
  from text our own code produced (messages,
  notes, labels, warnings, error sentences, display strings). Pass the structured
  value instead (a code, an id, typed fields) and render the sentence once, at the
  edge. English text is never a protocol between our own layers.
- A regex is acceptable only for text we do not control and cannot get in
  structured form. Then keep it in one named function at the boundary, with tests,
  and say in the summary that one was added and why. In review, flag every new
  regex.

# Orca orchestration preferences

Before coordinating or accepting supervised Orca work, choosing worker/reviewer
models, or handling a GLM/ZCode usage limit, read and follow
`~/.agents/orca-policy.md`. It owns my model preferences,  
quota-reset procedure and policy propagation requirements.

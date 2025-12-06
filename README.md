# Create issue, capture its number, and assign labels + assignee
cd /home/jeff/git/home-base
export COPILOT="jeffreyjmcknight"
ISSUE_NUMBER=$(gh issue create --title "Testing" --body "This is a test" --label "test,automated" --assignee "$COPILOT" --json number -q .number)
echo "Created issue #${ISSUE_NUMBER}"

# Create branch for the fix
git checkout -b fix/testing-${ISSUE_NUMBER}

# Make a minimal change linking the fix to the issue (append a note in README)
printf "\nFix: reference for issue #${ISSUE_NUMBER}\n" >> README.md

git add README.md
git commit -m "Fix: address Testing (#${ISSUE_NUMBER})"
git push --set-upstream origin fix/testing-${ISSUE_NUMBER}

# Create the PR and assign it to the Copilot agent, linking the issue
gh pr create --title "Fix: Testing (#${ISSUE_NUMBER})" --body "Closes #${ISSUE_NUMBER}\n\nThis is an automated test fix." --assignee "$COPILOT" --base main# home-base

Fix: reference for issue #

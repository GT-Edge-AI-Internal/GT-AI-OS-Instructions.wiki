# Agent Configuration

This guide covers configuration options for agents in GT AI OS.

## Editing Agent Configuration

### Accessing Edit Mode

1. Go to the agent's detail page
2. Click **Edit**
3. Make your changes
4. Click **Save**

## Agent Icon

Customize your agent's visual identity with a custom icon that appears on agent cards and in chat conversations.

### Uploading a Custom Icon

1. In edit mode, find the **Agent Icon** section
2. Click **Upload Image**
3. Select a PNG or JPEG image (max 2MB)
4. The preview updates immediately
5. Save your changes

### Icon Requirements

| Requirement | Value |
|-------------|-------|
| File formats | PNG, JPEG |
| Maximum size | 2MB |
| Recommended dimensions | Square (e.g., 256x256, 512x512) |

### Removing an Icon

1. In edit mode, find the **Agent Icon** section
2. Click **Remove** next to the current icon
3. The agent reverts to the default shape
4. Save your changes

### Tips for Good Icons

- Use a square image for best results
- Keep the design simple and recognizable at small sizes
- Ensure good contrast for visibility
- Consider using your organization's branding

## System Prompt Configuration

### Writing Effective Prompts

Your system prompt should include:

1. **Role Definition**: Who the agent is
2. **Capabilities**: What it can help with
3. **Constraints**: What it shouldn't do
4. **Tone**: How it should communicate
5. **Format**: How to structure responses

### Example Structure

```
# Role
You are [role description].

# Capabilities
You can help with:
- [capability 1]
- [capability 2]

# Guidelines
- [guideline 1]
- [guideline 2]

# Response Format
[formatting instructions]
```

## Model Parameters

### Temperature

Controls how predictable vs. creative the agent's responses are:

| Range | Behavior | Best For |
|-------|----------|----------|
| 0.0-0.3 | Focused, consistent, deterministic | Factual Q&A, technical support, data analysis |
| 0.4-0.7 | Balanced | General use (0.7 is the default) |
| 0.8-2.0 | Creative, varied, surprising | Brainstorming, creative writing, ideation |

**Tip:** Start with 0.7 and adjust based on results. Lower if you want more consistent answers; raise if responses feel too repetitive.

## Dataset Attachments

### Managing Attached Datasets

1. In edit mode, scroll to the **Dataset Selection** section
2. Use the search box to find datasets
3. Check boxes to attach, uncheck to detach
4. Click the X on dataset badges to remove them
5. Save changes

### Dataset Selection Tips

- Only attach relevant datasets
- Consider dataset size and quality
- Update attachments when datasets change
- The agent can search attached datasets for relevant information during conversations

## Easy Buttons

Easy buttons provide quick-access conversation starters (up to 10):

### Configuring Easy Buttons

1. In edit mode, find **Easy Buttons**
2. Click **Add Easy Button** to create new buttons
3. These appear as buttons in chat
4. Click the X to remove individual buttons

### Example Easy Buttons

- "Summarize this document"
- "Explain this code"
- "Help me draft an email"

## Export and Import

For exporting and importing agents, see [Sharing Agents](/agents/sharing).

## Troubleshooting

### Configuration Not Saving

- Verify all required fields are filled
- Check for validation errors
- Ensure you have edit permissions

### Agent Behaving Unexpectedly

- Review system prompt for clarity
- Check model parameters
- Verify attached datasets
- Test with simple queries first

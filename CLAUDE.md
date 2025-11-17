# CLAUDE.md - AI Assistant Guide

**Purpose:** This document provides comprehensive guidance for AI assistants (like Claude) working with this codebase.
**Audience:** AI coding assistants, automated tools, and future AI collaborators
**Last Updated:** 2025-11-17

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Working with Notebooks](#working-with-notebooks)
6. [Testing and Validation](#testing-and-validation)
7. [Common Tasks](#common-tasks)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)
10. [Best Practices](#best-practices)

---

## Repository Overview

### What This Repository Is

This is **Anthropic's official interactive tutorial for prompt engineering with Claude**, designed to teach developers how to engineer effective prompts through hands-on practice with Jupyter notebooks.

**Core Characteristics:**
- **Educational Resource:** Not a software application, but a learning curriculum
- **Interactive Content:** Jupyter notebooks with executable code cells
- **Multi-Platform:** Three implementation variants for different deployment scenarios
- **Production-Ready:** Used by thousands of learners, stable and well-tested

### What This Repository Is NOT

- ❌ Not a Python package/library to be installed
- ❌ Not a web application or API service
- ❌ Not a command-line tool
- ❌ Not a framework or SDK
- ❌ Not production inference code

**Implication:** When working with this repository, prioritize educational clarity over code optimization. Readability and learning experience trump performance.

---

## Codebase Structure

### High-Level Organization

```
/home/user/prompt-eng-interactive-tutorial/
│
├── README.md                          # Main entry point - course overview
├── .gitignore                         # Git exclusions
├── UPDATES.md                         # Status report (this session)
├── CLAUDE.md                          # This file - AI assistant guide
│
├── Anthropic 1P/                      # Implementation 1: Direct Anthropic API
│   ├── 00_Tutorial_How-To.ipynb      # Setup instructions
│   ├── 01-09_*.ipynb                 # 9 core chapters
│   ├── 10.1-10.3_Appendix_*.ipynb    # 3 appendix sections
│   └── hints.py                       # Exercise support
│
└── AmazonBedrock/                     # Implementation 2&3: AWS Bedrock
    ├── README.md                      # Bedrock setup guide
    ├── LICENSE                        # MIT No Attribution
    ├── CONTRIBUTING.md                # Contribution guidelines
    ├── requirements.txt               # Python dependencies
    │
    ├── anthropic/                     # Via Anthropic SDK
    │   ├── 00-09_*.ipynb             # Core chapters (14 notebooks)
    │   └── 10_1-10_4_*.ipynb         # 4 appendix sections
    │
    ├── boto3/                         # Via boto3 SDK
    │   ├── 00-09_*.ipynb             # Core chapters (14 notebooks)
    │   └── 10_1-10_4_*.ipynb         # 4 appendix sections
    │
    ├── cloudformation/                # AWS deployment automation
    │   └── workshop-v1-final-cfn.yml  # CloudFormation template
    │
    └── utils/                         # Shared utilities
        ├── __init__.py
        └── hints.py                   # Exercise hints and solutions
```

### File Naming Conventions

**Notebooks:**
- `00_Tutorial_How-To.ipynb` - Setup and prerequisites
- `01-09_*.ipynb` - Core curriculum (sequential)
- `10.1-10.4_Appendix_*.ipynb` - Advanced supplementary content

**Naming Patterns:**
- Numbers indicate order (01, 02, 03...)
- Underscores separate words in titles
- Descriptive names reflect chapter content
- `.ipynb` extension for all Jupyter notebooks

**Python Utilities:**
- `hints.py` - Exercise support (hints and solutions)
- `__init__.py` - Package initialization (currently minimal)

**Configuration:**
- `requirements.txt` - Python dependencies (AmazonBedrock only)
- `workshop-v1-final-cfn.yml` - AWS infrastructure template

---

## Development Workflows

### Workflow 1: Modifying Educational Content

**When:** Updating lesson content, exercises, or explanations

**Steps:**
1. **Identify target notebooks** across all three implementations
2. **Make consistent changes** to maintain parity
3. **Test exercise grading** functions still work
4. **Verify explanations** are clear and accurate
5. **Update hints.py** if exercise logic changes

**Example:**
```python
# If updating Chapter 5 exercise:
# 1. Edit Anthropic 1P/05_Formatting_Output_and_Speaking_for_Claude.ipynb
# 2. Edit AmazonBedrock/anthropic/05_Formatting_Output_and_Speaking_for_Claude.ipynb
# 3. Edit AmazonBedrock/boto3/05_Formatting_Output_and_Speaking_for_Claude.ipynb
# 4. Test grading function still passes/fails correctly
# 5. Update hints.py if needed
```

**Critical Rules:**
- ✅ Maintain consistency across all three implementations
- ✅ Keep educational tone friendly and approachable
- ✅ Test that grading functions work as intended
- ✅ Preserve existing exercise structure
- ❌ Don't change exercise numbers (breaks answer key)
- ❌ Don't remove grading functions
- ❌ Don't make breaking changes to `get_completion()` helper

### Workflow 2: Adding New Exercises

**When:** Creating additional practice opportunities

**Steps:**
1. **Design exercise** with clear learning objective
2. **Create grading function** using regex or custom logic
3. **Write hint** in `hints.py`
4. **Write solution** in `hints.py` (for complex exercises)
5. **Add to all three implementations**
6. **Update answer key** (external Google Sheet)

**Template:**
```python
# In notebook cell:
# Exercise X.Y - Title
# Description of what student should accomplish

# Prompt template - student edits this
PROMPT = "[Replace this text]"

# Get Claude's response
response = get_completion(PROMPT)

# Grading function
def grade_exercise(text):
    # Check for expected patterns
    pattern = re.compile(r'expected_pattern', re.DOTALL)
    return bool(pattern.match(text))

# Print results
print(response)
print("\n--------------------------- GRADING ---------------------------")
print("This exercise has been correctly solved:", grade_exercise(response))
```

```python
# In hints.py:
exercise_X_Y_hint = """The grading function is looking for [criteria].
Try [suggestion]."""

exercise_X_Y_solution = """
[Complete working solution with explanation]
"""
```

### Workflow 3: Updating Dependencies

**When:** Upgrading Python packages or SDK versions

**Steps:**
1. **Check compatibility** with all three implementations
2. **Update `requirements.txt`** in AmazonBedrock/
3. **Test notebooks** still execute correctly
4. **Update setup instructions** if API changes
5. **Document breaking changes** in commit message

**Example:**
```bash
# Check current versions
cd AmazonBedrock
pip list | grep anthropic

# Test upgrade in isolated environment
python -m venv test_env
source test_env/bin/activate
pip install anthropic --upgrade

# Run sample notebook to verify compatibility
jupyter notebook anthropic/01_Basic_Prompt_Structure.ipynb

# If successful, update requirements.txt
echo "anthropic==0.XX.X" >> requirements.txt
```

**Critical Considerations:**
- ⚠️ Anthropic SDK updates may change API signatures
- ⚠️ Test `get_completion()` helper function thoroughly
- ⚠️ Verify Messages API structure hasn't changed
- ⚠️ Check all three implementations (Anthropic 1P, anthropic/, boto3/)

### Workflow 4: Adding New Chapters

**When:** Expanding curriculum with new concepts

**Steps:**
1. **Plan chapter structure** (lesson → exercises → playground)
2. **Create notebooks** in all three implementations
3. **Write educational content** with clear examples
4. **Design progressive exercises** with auto-grading
5. **Add hints and solutions** to hints.py
6. **Update README.md** table of contents
7. **Test complete learning path**

**Chapter Structure Template:**
```
# Chapter X: Title

- [Lesson](#lesson)
- [Exercises](#exercises)
- [Example Playground](#example-playground)

## Setup
[Import statements and helper function setup]

## Lesson
[Educational content with examples]

## Exercises
[2-4 progressive exercises with grading]

## Example Playground
[Experimentation area with pre-filled examples]
```

---

## Key Conventions

### Code Style Conventions

#### 1. Helper Function Pattern

**All notebooks use a consistent `get_completion()` helper:**

```python
# Anthropic 1P variant:
def get_completion(prompt: str, system_prompt=""):
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        temperature=0.0,
        system=system_prompt,
        messages=[
          {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text
```

```python
# AmazonBedrock/anthropic variant:
def get_completion(prompt: str, system_prompt=""):
    message = client.messages.create(
        model=MODEL_NAME,
        max_tokens=2000,
        temperature=0.0,
        system=system_prompt,
        messages=[
          {"role": "user", "content": prompt}
        ]
    )
    return message.content[0].text
```

```python
# AmazonBedrock/boto3 variant:
def get_completion(prompt: str, system_prompt=""):
    message = [{"role": "user", "content": prompt}]
    body = json.dumps({
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 2000,
        "temperature": 0.0,
        "system": system_prompt,
        "messages": message
    })
    response = bedrock_runtime.invoke_model(
        modelId=MODEL_NAME,
        body=body
    )
    response_body = json.loads(response['body'].read())
    return response_body['content'][0]['text']
```

**Convention Rules:**
- ✅ Always accept `prompt: str` and optional `system_prompt=""`
- ✅ Always return `str` (Claude's text response)
- ✅ Always use `temperature=0.0` for deterministic results
- ✅ Always use `max_tokens=2000`
- ✅ Keep function signature identical across implementations
- ❌ Don't add additional parameters without updating all implementations
- ❌ Don't change default temperature or max_tokens

#### 2. Exercise Grading Pattern

```python
# Standard grading function structure:
def grade_exercise(text):
    # Simple pattern matching:
    return bool(re.search(r'expected_word', text))

    # OR complex pattern:
    pattern = re.compile(r'^(?=.*word1)(?=.*word2).*$', re.DOTALL)
    return bool(pattern.match(text))

    # OR custom logic:
    return len(text.split()) > 100 and "keyword" in text
```

**Grading Function Principles:**
- ✅ Return boolean (`True` = passed, `False` = failed)
- ✅ Use regex for pattern matching
- ✅ Be flexible (multiple valid solutions)
- ✅ Check for key concepts, not exact wording
- ❌ Don't be overly strict (frustrates learners)
- ❌ Don't require exact punctuation/capitalization unless relevant

#### 3. Variable Naming

```python
# Standard variable names used throughout:
PROMPT = "..."           # User message to Claude
SYSTEM_PROMPT = "..."    # System instructions
MODEL_NAME = "..."       # Claude model identifier
API_KEY = "..."          # Authentication token

# Template variables (uppercase with curly braces):
TOPIC = "..."
PROMPT = f"Write about {TOPIC}"

# Or with placeholders for later substitution:
PROMPT_TEMPLATE = "Write about {TOPIC}"
PROMPT = PROMPT_TEMPLATE.format(TOPIC="cats")
```

**Convention Rules:**
- ✅ Use UPPERCASE for prompt-related variables
- ✅ Use `{VARIABLE}` format for template placeholders
- ✅ Use descriptive names (SYSTEM_PROMPT, not SP)
- ❌ Don't use lowercase for prompts (inconsistent with examples)

#### 4. Markdown Cell Structure

```markdown
# Chapter Title (h1 - only at top)

## Section Title (h2 - for lesson, exercises, playground)

### Subsection Title (h3 - for exercise numbers)

#### Minor Heading (h4 - for examples)

**Bold** for emphasis
`code` for inline code
```language for code blocks
```

**Convention Rules:**
- ✅ One h1 per notebook (chapter title)
- ✅ Use h2 for major sections
- ✅ Use h3 for individual exercises
- ✅ Include navigation links at top
- ❌ Don't skip heading levels (h1 → h3)

### Educational Conventions

#### 1. Progressive Difficulty

Exercises within each chapter should follow this pattern:
1. **First exercise:** Direct application of lesson concept
2. **Middle exercises:** Require synthesis of multiple concepts
3. **Final exercise:** Creative application or edge cases

#### 2. Hint System Philosophy

```python
# Good hint - guides without spoiling:
exercise_X_hint = """The grading function is looking for [criteria].
Try [general approach without exact solution]."""

# Bad hint - gives away answer:
exercise_X_hint = """Just write: '[exact solution]'"""
```

**Hint Principles:**
- ✅ Explain grading criteria
- ✅ Suggest approach or strategy
- ✅ Reference related lesson sections
- ✅ Encourage experimentation
- ❌ Don't provide exact solution (unless in `_solution` variable)
- ❌ Don't be vague and unhelpful

#### 3. Example Playground Purpose

Every notebook ends with an "Example Playground" section:
- **Purpose:** Safe experimentation without modifying lesson content
- **Content:** Copies of interesting examples from lesson
- **Encouragement:** Students should modify and explore freely

**When modifying:**
- ✅ Keep playground examples simple and interesting
- ✅ Ensure they run without errors initially
- ✅ Include variety (simple, complex, edge cases)
- ❌ Don't add new concepts not covered in lesson

---

## Working with Notebooks

### Notebook Cell Types

#### Code Cells

**Purpose:** Executable Python code
**Best Practices:**
- One logical unit per cell (setup, example, exercise)
- Include comments for complex logic
- Print results immediately (don't require running multiple cells)

#### Markdown Cells

**Purpose:** Educational explanations, instructions, headings
**Best Practices:**
- Use headings for navigation
- Keep paragraphs concise (3-5 sentences)
- Use bullet points for lists
- Include links to Anthropic docs for deep dives

### Cell Execution Order

**Critical Rule:** Notebooks should be executable **top-to-bottom** in order.

**Implications:**
- ✅ Setup cell must be first code cell
- ✅ Variables defined in earlier cells can be used later
- ✅ Each exercise should be self-contained within its cells
- ❌ Don't reference variables defined later in notebook
- ❌ Don't require running cells out of order

### Testing Notebooks

```bash
# Method 1: Manual execution
jupyter notebook path/to/notebook.ipynb
# Run "Cell → Run All" and verify no errors

# Method 2: Automated testing (requires nbmake)
pytest --nbmake path/to/notebook.ipynb

# Method 3: Convert and execute
jupyter nbconvert --to notebook --execute path/to/notebook.ipynb
```

**What to verify:**
- ✅ All cells execute without errors
- ✅ Grading functions return expected True/False
- ✅ API calls succeed (requires valid API key)
- ✅ Output is educational and clear
- ✅ No leftover execution counts from development

### Modifying Notebooks Programmatically

```python
# When AI assistants need to edit notebooks:
import json

# Read notebook
with open('notebook.ipynb', 'r') as f:
    nb = json.load(f)

# Access cells
for cell in nb['cells']:
    if cell['cell_type'] == 'code':
        source = ''.join(cell['source'])
        # Modify source

    elif cell['cell_type'] == 'markdown':
        # Modify markdown content
        pass

# Write back
with open('notebook.ipynb', 'w') as f:
    json.dump(nb, f, indent=1)
```

**Caution:**
- ⚠️ Preserve notebook metadata
- ⚠️ Maintain cell IDs if present
- ⚠️ Use proper JSON formatting
- ⚠️ Test notebook after programmatic changes

**Recommendation:** Use the NotebookEdit tool if available, or manual editing in Jupyter interface for complex changes.

---

## Testing and Validation

### Exercise Validation

**Every exercise should be tested for:**

1. **Passing Solution:** Verify intended solution grades as True
2. **Failing Solution:** Verify empty/wrong answer grades as False
3. **Edge Cases:** Test boundary conditions
4. **Hint Accuracy:** Ensure hint leads to passing solution

**Test Script Example:**
```python
# Test exercise grading
def test_exercise_1_1():
    # Test passing solution
    passing = "1 2 3"
    assert grade_exercise(passing) == True

    # Test failing solution
    failing = "one two three"
    assert grade_exercise(failing) == False

    # Test edge case
    edge = "Here are the numbers: 1, 2, and 3!"
    assert grade_exercise(edge) == True  # Should still pass
```

### Multi-Implementation Consistency

**When making changes, verify consistency:**

```bash
# Check for consistent chapter presence
ls "Anthropic 1P/"*_*.ipynb
ls "AmazonBedrock/anthropic/"*_*.ipynb
ls "AmazonBedrock/boto3/"*_*.ipynb

# Compare exercise counts (should be same)
grep -r "grade_exercise" "Anthropic 1P/"
grep -r "grade_exercise" "AmazonBedrock/anthropic/"
grep -r "grade_exercise" "AmazonBedrock/boto3/"
```

**Consistency Checklist:**
- ✅ Same number of notebooks in each implementation
- ✅ Same chapter titles and numbers
- ✅ Same exercise objectives
- ✅ Same grading criteria
- ✅ Same educational content
- ⚠️ Different only in API setup code

### Integration Testing

**For CloudFormation deployments:**

```bash
# Validate CloudFormation template
aws cloudformation validate-template \
  --template-body file://AmazonBedrock/cloudformation/workshop-v1-final-cfn.yml

# Test deployment (use test AWS account)
aws cloudformation create-stack \
  --stack-name prompt-eng-test \
  --template-body file://AmazonBedrock/cloudformation/workshop-v1-final-cfn.yml \
  --capabilities CAPABILITY_IAM

# Verify SageMaker notebook instance created
aws sagemaker list-notebook-instances
```

---

## Common Tasks

### Task 1: Update SDK Version

**Scenario:** New anthropic SDK released with improvements

**Steps:**
```bash
# 1. Check current version
grep anthropic AmazonBedrock/requirements.txt

# 2. Review changelog
# Visit: https://github.com/anthropics/anthropic-sdk-python/releases

# 3. Test in isolated environment
python -m venv test_env
source test_env/bin/activate
pip install anthropic==NEW_VERSION

# 4. Test compatibility
# Run sample notebooks, verify get_completion() still works

# 5. Update requirements.txt
sed -i 's/anthropic==OLD_VERSION/anthropic==NEW_VERSION/' AmazonBedrock/requirements.txt

# 6. Update Anthropic 1P notebooks if needed
# Check setup cells for version-specific code

# 7. Test all three implementations
# Verify consistency across Anthropic 1P, anthropic/, boto3/

# 8. Commit with descriptive message
git add AmazonBedrock/requirements.txt
git commit -m "Update anthropic SDK from OLD_VERSION to NEW_VERSION

- Tested compatibility across all implementations
- No breaking changes to get_completion() helper
- All exercises still grade correctly"
```

### Task 2: Add New Prompt Engineering Technique

**Scenario:** Anthropic releases new prompting best practice

**Steps:**
1. **Determine appropriate chapter** (new chapter vs. appendix)
2. **Design lesson structure:**
   - Introduction to technique
   - 2-3 examples showing technique
   - Comparison with/without technique
   - 2-3 exercises for practice
3. **Create notebook in all three implementations**
4. **Add exercises with grading functions**
5. **Write hints in hints.py**
6. **Update README.md table of contents**
7. **Create answer key entries** (external Google Sheet)

**Template Location:** Follow structure from existing chapters

### Task 3: Fix Grading Function Bug

**Scenario:** Exercise grading function has false positives/negatives

**Steps:**
```python
# 1. Identify problematic grading function
# Example: Exercise 5.2 fails for valid solutions

# 2. Analyze current grading logic
def grade_exercise(text):
    # Current (buggy) version
    return len(text.split('\n')) > 5 and "cat" in text and "<haiku>" in text

# 3. Test with failing valid solution
valid_solution = """<haiku>
Whiskers twitch softly
Silent paws on moonlit path
Cat dreams of the hunt
</haiku>

<haiku>
Purring ball of fur
Curled up in afternoon sun
Contentment embodied
</haiku>"""

# This should pass but fails because \n count is wrong

# 4. Fix grading function
def grade_exercise(text):
    # Fixed version - more flexible
    has_cat = "cat" in text.lower()
    has_haiku_tags = "<haiku>" in text
    has_multiple_haikus = text.count("<haiku>") >= 2
    return has_cat and has_haiku_tags and has_multiple_haikus

# 5. Test with multiple cases
# Test: valid solution (should pass)
# Test: single haiku (should fail)
# Test: no haiku tags (should fail)
# Test: no cat mention (should fail)

# 6. Update in all three implementations
# Update hint if grading criteria changed
```

### Task 4: Improve Educational Explanation

**Scenario:** Lesson explanation is confusing to learners

**Steps:**
1. **Identify confusing section** in markdown cell
2. **Analyze why it's confusing:**
   - Too technical?
   - Missing example?
   - Assumes too much prior knowledge?
   - Not concrete enough?
3. **Revise with educational best practices:**
   - Start with concrete example
   - Explain "why" before "how"
   - Use analogies for complex concepts
   - Add visual structure (bullet points, headings)
   - Include comparison examples
4. **Test with fresh perspective** (read aloud, use simple language checker)
5. **Update across all implementations**

**Example Revision:**
```markdown
# Before (confusing):
System prompts exist separately from the user/assistant message array and
provide global context for the conversation.

# After (clear):
### System Prompts

Think of system prompts as "behind-the-scenes instructions" for Claude.
While user/assistant messages are the conversation, the system prompt
sets the rules and context for the entire conversation.

**Example:** If you're building a customer service bot:
- **System prompt:** "You are a helpful customer service agent for ACME Corp.
  Be professional, concise, and always apologize for any inconvenience."
- **User message:** "My order is late!"
- **Claude's response:** Will follow system prompt guidelines (professional,
  apologetic) while addressing the user's specific message.
```

### Task 5: Add Industry-Specific Use Case

**Scenario:** Add healthcare prompt engineering example to Chapter 9

**Steps:**
1. **Research domain-specific requirements** (HIPAA, medical terminology, etc.)
2. **Design realistic scenario** (patient triage, medical coding, etc.)
3. **Apply 10-element framework from Chapter 9:**
   - User role (healthcare professional)
   - Task context (hospital setting, specific department)
   - Tone context (professional, empathetic, precise)
   - Detailed task description
   - Examples (2-3 medical scenarios)
   - Input data format (patient records, symptoms)
   - Immediate task
   - Precognition (step-by-step medical reasoning)
   - Output formatting (structured medical notes)
   - Prefilling (standardized medical format)
4. **Create notebook section** with explanation and example
5. **Add exercise** with medical scenario grading
6. **Review for accuracy** (consult domain expert if possible)
7. **Update across implementations**

---

## Deployment

### Local Development Setup

```bash
# Clone repository
git clone <repository-url>
cd prompt-eng-interactive-tutorial

# Choose implementation:

# Option 1: Anthropic 1P (direct API)
cd "Anthropic 1P"
pip install anthropic jupyter
export API_KEY="your-anthropic-api-key"
jupyter notebook

# Option 2: Amazon Bedrock
cd AmazonBedrock
pip install -r requirements.txt
aws configure  # Setup AWS credentials
jupyter notebook

# Open 00_Tutorial_How-To.ipynb to start
```

### AWS SageMaker Deployment

```bash
# Deploy using CloudFormation
aws cloudformation create-stack \
  --stack-name anthropic-prompt-eng-tutorial \
  --template-body file://AmazonBedrock/cloudformation/workshop-v1-final-cfn.yml \
  --capabilities CAPABILITY_IAM \
  --parameters \
    ParameterKey=NotebookInstanceType,ParameterValue=ml.t3.large

# Monitor deployment
aws cloudformation describe-stacks \
  --stack-name anthropic-prompt-eng-tutorial

# Access SageMaker notebook
# Navigate to SageMaker console → Notebook instances
# Click "Open JupyterLab" on created instance
```

### Google Sheets Deployment

**Note:** Google Sheets version is external to this repository

**For learners:**
1. Visit: https://docs.google.com/spreadsheets/d/19jzLgRruG9kjUQNKtCg1ZjdD6l6weA6qRXG5zLIAhC8/edit?usp=sharing
2. Install Claude for Sheets extension
3. Follow tutorial in spreadsheet

**For maintainers:**
- Google Sheets version is maintained separately
- Sync content changes manually
- Coordinate with Anthropic team for updates

---

## Troubleshooting

### Common Issues

#### Issue 1: API Key Not Found

**Symptoms:**
```python
AuthenticationError: Invalid API key
```

**Solutions:**
```python
# For Anthropic 1P:
# In first notebook (00_Tutorial_How-To.ipynb), run:
%store API_KEY
%store MODEL_NAME

# Verify storage:
%store -r API_KEY
print(API_KEY[:10] + "...")  # Should show first 10 chars

# For Bedrock:
# Check AWS credentials:
aws sts get-caller-identity
aws bedrock list-foundation-models
```

#### Issue 2: Grading Function Always Fails

**Symptoms:**
```
This exercise has been correctly solved: False
# Even with correct solution
```

**Debug Steps:**
```python
# 1. Print Claude's actual response
response = get_completion(PROMPT)
print("=== CLAUDE'S RESPONSE ===")
print(response)
print("=== END RESPONSE ===")

# 2. Print what grading function is checking
print("\n=== GRADING DEBUG ===")
print(f"Looking for pattern: {pattern.pattern}")
print(f"Found in response: {bool(pattern.search(response))}")

# 3. Test grading function directly
print("\n=== MANUAL TEST ===")
test_response = "Expected output format"
print(f"Manual test passes: {grade_exercise(test_response)}")
```

**Common Causes:**
- Regex pattern too strict
- Case sensitivity issues (`re.IGNORECASE` flag might help)
- Expecting exact format Claude doesn't consistently produce
- Whitespace differences

#### Issue 3: Notebook Cells Out of Order

**Symptoms:**
```python
NameError: name 'get_completion' is not defined
```

**Solution:**
```python
# Run setup cell first (usually second code cell in notebook)
# Look for cell with:
# - pip install anthropic
# - import statements
# - get_completion() function definition

# Then run "Cell → Run All" from menu
```

#### Issue 4: Model Not Found

**Symptoms:**
```python
ModelNotFoundError: claude-3-haiku-20240307
```

**Solutions:**
```python
# For Bedrock: Check model access
aws bedrock list-foundation-models \
  --query "modelSummaries[?contains(modelId, 'claude')].modelId"

# Request model access in AWS Console:
# Bedrock → Model access → Request access

# For Anthropic 1P: Verify model name
MODEL_NAME = "claude-3-haiku-20240307"  # Check spelling
```

#### Issue 5: CloudFormation Deployment Fails

**Symptoms:**
```
Stack creation failed: InsufficientCapabilities
```

**Solution:**
```bash
# Add CAPABILITY_IAM flag
aws cloudformation create-stack \
  --stack-name prompt-eng-tutorial \
  --template-body file://AmazonBedrock/cloudformation/workshop-v1-final-cfn.yml \
  --capabilities CAPABILITY_IAM  # Required for IAM role creation
```

### Debugging Strategies

#### Strategy 1: Isolate the Problem

```python
# Test each component separately:

# 1. Test API connection
print(client.messages.create(
    model=MODEL_NAME,
    max_tokens=10,
    messages=[{"role": "user", "content": "Hi"}]
).content[0].text)

# 2. Test helper function
print(get_completion("Hi"))

# 3. Test grading function
print(grade_exercise("test input"))

# 4. Test full exercise flow
response = get_completion(PROMPT)
print(response)
print(grade_exercise(response))
```

#### Strategy 2: Compare Across Implementations

```bash
# If one implementation works but another doesn't:
# Compare setup cells

# Anthropic 1P:
jupyter nbconvert --to script "Anthropic 1P/01_*.ipynb"

# Bedrock/Anthropic:
jupyter nbconvert --to script "AmazonBedrock/anthropic/01_*.ipynb"

# Diff the setup code:
diff "Anthropic 1P/01_*.py" "AmazonBedrock/anthropic/01_*.py"
```

#### Strategy 3: Check Dependencies

```bash
# Verify package versions
pip list | grep -E '(anthropic|boto3)'

# Check for conflicts
pip check

# Reinstall if needed
pip install --force-reinstall anthropic
```

---

## Best Practices

### For AI Assistants Working with This Repository

#### 1. Preserve Educational Intent

**Do:**
- ✅ Maintain friendly, approachable tone
- ✅ Keep explanations clear and jargon-free
- ✅ Include concrete examples
- ✅ Preserve progressive difficulty
- ✅ Test that exercises still teach intended concept

**Don't:**
- ❌ Make explanations overly technical
- ❌ Remove examples to save space
- ❌ Change exercise difficulty without adjusting hints
- ❌ Optimize code at expense of readability

#### 2. Maintain Consistency

**Critical Consistency Points:**
- ✅ All three implementations teach same concepts
- ✅ Exercise numbering matches across versions
- ✅ Grading criteria identical across implementations
- ✅ Helper function signatures never change
- ✅ Variable naming conventions consistent

**Before making changes:**
1. Identify which implementations are affected
2. Make changes to all simultaneously
3. Test each implementation
4. Verify consistency with git diff

#### 3. Test Thoroughly

**Testing Checklist:**
```bash
# 1. Notebook executes without errors
jupyter nbconvert --to notebook --execute notebook.ipynb

# 2. Exercises grade correctly
# Run each exercise cell, verify True for correct, False for incorrect

# 3. Links work
# Click all markdown links to Anthropic docs

# 4. Consistency across implementations
# Compare corresponding notebooks in all three folders

# 5. Hints are helpful
# Verify hint leads to passing solution without giving exact answer
```

#### 4. Document Changes

**Good commit messages:**
```bash
# Good (specific, explains why):
git commit -m "Update Chapter 5 grading to accept multiple haiku formats

- Previous regex required exact <haiku> tag placement
- Students were writing correct haikus but failing due to whitespace
- New grading checks for tag presence and cat mention, flexible on format
- Updated hint to clarify format requirements
- Tested across all three implementations"

# Bad (vague):
git commit -m "Fix chapter 5"
```

#### 5. Respect Learning Journey

**When adding content:**
- Only introduce concepts after prerequisites are covered
- Don't reference techniques from later chapters
- Include "See Chapter X" forward references when appropriate
- Ensure each chapter builds on previous knowledge

**Example:**
```markdown
# Good (Chapter 4):
In later chapters, we'll learn how examples can further improve Claude's
performance (Chapter 7: Using Examples).

# Bad (Chapter 2):
You should use few-shot prompting with XML tags for optimal results.
# (Concepts not yet introduced!)
```

#### 6. Handle API Changes Gracefully

**When Anthropic updates APIs:**
1. **Assess impact** on educational content
2. **Maintain backward compatibility** if possible
3. **Update incrementally** (don't break all notebooks at once)
4. **Document migration path** for existing users
5. **Test extensively** before committing

**Example approach:**
```python
# Support both old and new API patterns
try:
    # New API pattern (preferred)
    response = client.messages.create(...)
except AttributeError:
    # Old API pattern (fallback)
    response = client.completions.create(...)
```

#### 7. Internationalization Considerations

**Current state:** English only

**Future-proofing:**
- Use clear, simple English (easier to translate)
- Avoid idioms and cultural references
- Structure content with i18n in mind
- Keep UI strings separate from code where possible

#### 8. Accessibility

**Best practices:**
- Use descriptive link text (not "click here")
- Provide alt text concepts for examples
- Ensure code examples have sufficient context
- Use headings hierarchically for screen readers

---

## Advanced Topics

### Contributing to This Repository

**For AI assistants helping users contribute:**

1. **Review CONTRIBUTING.md** in AmazonBedrock/
2. **Follow fork-and-pull-request workflow:**
   ```bash
   git checkout -b feature/descriptive-name
   # Make changes
   git commit -m "Descriptive message"
   git push origin feature/descriptive-name
   # Create pull request
   ```
3. **Ensure all three implementations updated**
4. **Test thoroughly before submitting**
5. **Write clear PR description** explaining changes and why

### Extending to Other Platforms

**Azure OpenAI:**
- Would need new implementation folder
- Similar structure to Bedrock variants
- Different API client setup
- Same educational content

**Google Cloud Vertex AI:**
- Another implementation variant
- Would follow same pattern
- Maintain consistency with existing versions

### Automation Opportunities

**Potential automation:**
1. **Consistency checker:** Verify all three implementations have same exercises
2. **Notebook tester:** Automated execution of all notebooks
3. **Grading validator:** Test grading functions with known inputs
4. **Link checker:** Verify external documentation links
5. **Dependency updater:** Alert when new SDK versions available

---

## Quick Reference

### Essential Files

| File | Purpose | When to Edit |
|------|---------|--------------|
| `README.md` | Course overview | Adding chapters, updating links |
| `requirements.txt` | Python deps | Updating packages |
| `hints.py` | Exercise support | Adding/modifying exercises |
| `*.ipynb` | Lesson content | Educational content changes |
| `workshop-v1-final-cfn.yml` | AWS deployment | Infrastructure changes |

### Essential Commands

```bash
# Start Jupyter
jupyter notebook

# Test notebook execution
jupyter nbconvert --to notebook --execute notebook.ipynb

# Convert notebook to script
jupyter nbconvert --to script notebook.ipynb

# Check Python packages
pip list | grep anthropic

# Validate CloudFormation
aws cloudformation validate-template --template-body file://template.yml
```

### Key Contacts and Resources

**Documentation:**
- Anthropic API Docs: https://docs.anthropic.com
- Messages API Reference: https://docs.anthropic.com/claude/reference/messages_post
- Prompt Engineering Guide: https://docs.anthropic.com/claude/docs/prompt-engineering

**Answer Key:**
- Google Sheets: https://docs.google.com/spreadsheets/d/1jIxjzUWG-6xBVIa2ay6yDpLyeuOh_hR_ZB75a47KX_E/edit

**Related Resources:**
- Claude for Sheets: https://docs.anthropic.com/claude/docs/claude-for-sheets
- AWS Bedrock: https://aws.amazon.com/bedrock/

---

## Conclusion

This codebase is an **educational resource** first and foremost. When working with it:

1. **Prioritize learning experience** over code optimization
2. **Maintain consistency** across all three implementations
3. **Test thoroughly** - thousands of learners depend on this working correctly
4. **Document changes** clearly for future maintainers
5. **Preserve the friendly, approachable tone** that makes learning effective

Remember: Every change should make the learning experience **better**, not just the code more elegant.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained By:** AI assistants working with this codebase
**Questions?** Refer to CONTRIBUTING.md or repository maintainers

# Checklist
Activity B Checklist

# Checklist
## Understanding Requirments
- Identify target audience
- List functional requirments
    - These describe what the system or product should do. They specify actions or behaviors of a system in response to certain inputs or conditions. These requirements are usually detailed and specific.
- List non-functional requirments
    - Requirement that specifies criteria that can be used to judge the operation of a system, rather than specific behaviours. They are contrasted with functional requirements that define specific behavior or functions.
- Identify constraints
## User Research
- Create user personas based on brief
- Identify user needs, pain points, motivations
- Produce user stories (e.g., “As a user I want to…”)
- Create user journeys or task flows
- Explain how your design decisions relate to user needs
## Low Fidelity Wireframes
- Create rough wireframes for each page
- Ensure consisent layout
- Label design
- Show links
- Annotate and justify placements
## High Fidelity UI Designs
- Produce detailed designs
- Choose and apply a consistent colour pallete
- Apply branding
- Ensure consistent typography
## Accesibility Compliance
- Check colour contrast meets WCAG AA
- Ensure font sizes are readable
- Provide alternative text for images/icons
- Ensure buttons and controls are large enough to ta
- Avoid relying on colour alone to convey informatio
- Make navigation accessible and predictable
## Interaction Design
- Include hover states, pressed states, and disabled states for buttons
- Show error messages / form validation
- Show success messages or confirmation screens
- Include animations or transitions if relevant
- Ensure interactions are consistent across screens
## Technical Feasibility
- Use components that can be implemented using HTML/CSS/JS
- Ensure the design is responsive across devices
- Check that features fit within the project scope
- Provide notes for developers (padding, sizes, behaviour)
## Design Rationale / Justification
- Explain why you chose the layout style
- Explain your colour palette choices
- Explain typography choices
- Show how your design meets user needs
- Explain how accessibility is supported
- Link design decisions back to the client brief













from flask import Flask, render_template, request, escape

app = Flask(__name__)

@app.route('/', methods=['GET', 'POST'])
def home():
    message = ""
    if request.method == 'POST':
        name = request.form.get('name')
        if not name:
            message = "Please enter your name!"
        else:
            # Escaping user input for security
            safe_name = escape(name)
            message = f"Hello, {safe_name}!"
    return render_template('index.html', message=message)

if __name__ == '__main__':
    app.run(debug=True)

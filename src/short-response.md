# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: Accessibility

What is accessibility and why does it matter? Name at least two ways that labels make our form inputs more accessible?

**Your Answer:**
Accessibility are features that a programmer adds to make their applications useable for everyone. This is usually for people with disabilities, such as visual impairment, who would otherwise be prevented from interacting with the application. Labels make form inputs more accessible because the labels usually tell you what a certain element is like if an element is a link or image, and browsers can read those things
## Question 2: The `name` vs `id` Attribute

`for`, `name` and `id` are attributes we put on form labels and inputs, but they serve different purposes. Explain what each attribute is used for.

**Your Answer:**
- `id` is used for when a programmer wants to select that specific element to use css with. A single `id` can only be put into a single element 
- `name` is used for naming an input which tells the programmer what data is being submitted
- `for` is similar to an id where you use it when you want to select an input by giving it the same name as the input value

## Question 3: Input Types

Why do we use specific input types like `type="email"` or `type="number"` instead of just using `type="text"` for everything? What advantages do they provide?

**Your Answer:**
We use specific input types for consistency. Input types like number and email usually add a restriction that text doesn't like, such as how number will make it so that you can only type in numbers and email, forcing you to add an @email.com to the inputs. Without these restrictions, users can accidentally do something unintended, like putting their email inside of their phone number input. These types of restrictions prevent these mistakes from happening and allow the form to give the programmer as accurate information as possible.


## Question 4: Form Submission

Form data is typically sent to a server (a computer that receives the data and does something with it). Provide an example of a real web application that uses a form and, to the best of your ability, explain what the application does with that form data.

**Your Answer:**
Most web applications uses forms to allow users to sign up. Amazon for example, has a registration page that requires you're full name and creating a password both using a text input. And an email which uses the email input. Once you fill in the information the application takes your email and uses it to send you a notification for a security passcode which is another text input. Afterwards, the application takes your name, email, and passcode and stores it in a database and uses your email to send you more notifications.
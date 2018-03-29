When writing code for yourself, you can structure your code however you like and make it as ugly or beautiful as your commitment to the code may be.  However, When you are instructional or sample code for the purpose of teaching others, clarity and cleanliness will make your code much more approachable and consumable.

_The following practices will improve your learner / code consumer's experience._  👩‍💻 💯

* [Coding Practices](#coding-practices)
* [Code Styling](#code-styling)
* [Individual Files](#individual-files)
* [Repositories](#repositories)


# Principles
Even if you aren't coding in Python, the [Zen of Python](https://www.python.org/dev/peps/pep-0020/) statements are good principles to live by when thinking about the clarity of your code and can serve as guides in your decision making processes.


# Coding Practices
_**Substance:**  What should be in your code?_

## Intuitive Variable and Function Names
_**Do:**_ Use names that describe the contents of your variables or the purposes or actions being carried out by your functions.  Does your variable hold a list of names?  You could simply call it `names` (note that it is plural, simple and descriptive).  Does your function prompt a user for some data and return the result?  You could just call it: `prompt_user_for_data()` - if that is descriptive enouch and doesn't clash with some other part of your code.

_**Don't:**_ Use trivial names (like `a`, `i` or `j`) unless the contents of the variable are trivial.  Remember that new learners are not established coders.  They can spend thought cycles and get tripped-up trying to figure out what even a simple index variable is doing.  Using simple, but more descriptive, names like `index` instead of `i` can make your code much clearer and easier for a learner to consume.

## Include an Appropriate Level of Error Checking
This is more of an art than a science, but the following principles can be a guide to help you gauge whether you have too much or not enough error checking and handling:

1. When something has gone wrong, it is indeed a good thing to display an error.
2. Think about what could go wrong and the error that will be raised, is the error descriptive enough to at least hint the user as to what has happened (and where)?
3. Does your error checking code distract-from or clarify your primary code's purpose?  If so, consider:
   * **Simplify:** Simplify your error checking _(reduce the volume, use clearer names, etc.)_
   * **Hide It:** Refactor your error checking into a function or module
   * **Remove It:**  If you removed it, what would happen?  Would the user get some other error?  Is that error sufficient?

_**Example - Minimal Checking:**_  When working with APIs, you should probably always do a simple check of the response code or contents to ensure your request was successful, and raise a descriptive error if it wasn't.  Without checking that the response was successful, the user will probably get an error further done the line and the error probably won't be descriptive of the fact that the API request failed (i.e. get a "JSON Parsing Error" as opposed to a "404 Request Denied" error).  _Good errors_ let your learners know where to start looking.

_**Example - Too Much Error Checking:**_  For instructional code, you probably don't want to clutter up your code with tons of input validation checking.  This might be good practice if you were writing "production" code, but it can clutter up instructional code and make it hard to follow the intent of your code.  A good middle ground here is to include language and use-case appropriate documentation to clearly and cleanly describe what types of input are expected.


# Code Styling
In life, it is cool to have your own style.  In code, it is generally annoying to other coders who are trying to work with, understand or modify your code.  This practice is simple:

> Learn the _industry practices_ for the language you are working with, and follow those.

If there are several conflicting options:  Is one more established than the others?  Is one rapidly growing in adoption? ...pick one.  Learning and using an industry-adopted style guide makes your code styling "defensible" even if another code prefers a different one.

Broad industry use also makes your life easier, as there are likely linting and code formatting tools that will help you write clean and consistently formatted code.

> Always lint your instructional code.


# Individual Files
When sharing individual files either through GISTs or some other distribution, you should do the following:

1. **Header** - Always include a docstring or comment at the top of the file that serves as the documentation for your code.  This should include the following, as applicable:
   * **Dependencies** - A clear description of any dependencies that must be installed for your code to function, and brief installation instructions (or pointers to installation instructions) to guide the user in installing the needed dependencies.
   * **Usage** - Brief instructions on how to use your code.

2. **Copyright and License Notice** - Always include the appropriate license and copyright notice either in the header (above) and/or in an language or use-case appropriate meta-data field.

3. **Author and Contributors Attribution** - Give credit where credit is due.  While optional, it is recommended that you include the author's and contributors' names and e-mail addresses.

4. **Structure** - Always structure your code in a clear and methodical way.  If your language or use-case has established conventions, use those.


# Repositories
When your instructional code grows to be more than a single file, clarity and cleanliness of your repository is just as important as the cleanliness of your code - your repository structure and layout is an API.

**Principles:**
* **Always Include a LICENSE** - A repository without a LICENSE essentially means that no one has license or permission to use it.  If you intend for people to use it, then you must include a license.  Which license to use is a larger question beyond the scope of this page, but for Cisco Sample Code sharing purposes, I would recommend that you first consider the [Cisco Sample Code License](https://github.com/CiscoSE/cisco-sample-code).

* **Always Include a README** - Good documentation is almost as important as good code.  In fact you may write great code that never gets used because it doesn't have any documentation.  Good documentation should start with your project's README and grow as needed from there.  _Note:_ You can put a README in sub-folders and they will be rendered as people navigate your repo's directories on GitHub.  This can be a simple but effective way to incrementally document your instructional repository's contents.

* **Use Short and Simple Directory Names** - Long directory names needlessly complicate instructions that you might need to provide to a user.  You might just be saying, "run this file," but when your instruction looks like this: `$ ./this-is-a-really-long-directory-name-that-i-made-because-i-thought-it-was-cool/myscript` your simple instruction can look complicated and become error prone.  Things get exponentially worse when you nest directories.  🤦‍♂️

* **No Spaces in File or Directory Names** - Putting spaces in your file or directory names means that they have to be quoted or escaped when working with them from the command line.  Again, needless complexity and something that can trip-up new learners.  Don't do it.  Use short names with dashes or underscores if neccessary.

Depending on your project's intent (and license ~ sample code vs. open source) it is a good practice to include additional respository documents like a `CONTRIBUTING`, `CODE_OF_CONDUCT`, and etc.  GitHub will politely remind you to create these additonal docs.

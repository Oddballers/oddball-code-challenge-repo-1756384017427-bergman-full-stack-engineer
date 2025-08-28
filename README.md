# oddball-code-challenge-repo-1756384017427-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Hi Josh! Welcome to the coding challenge for the Full Stack Engineer position at Wilcore. In this challenge, you will be implementing a simple form submission application. The application will consist of a front-end built with React and a back-end powered by Ruby on Rails. Your goal is to create a dynamic form that collects user data, validates the inputs, and submits the data to a REST API.

You will be provided with starter code that contains some bugs. Your task is to identify and fix these bugs, implement the required features, and ensure that your code adheres to best practices for accessibility and performance.

## Requirements
1. **Front-End (React)**
   - Create a form that collects the following user information:
     - Name
     - Email
     - Phone Number
   - Implement validation for the fields:
     - Name should be required.
     - Email should be in the correct format.
     - Phone number should only contain digits and be required.
   - Use reusable React components to build your form.
   - Ensure that your form is accessible and compliant with WCAG standards.

2. **Back-End (Ruby on Rails)**
   - Create a Rails API with a single endpoint to handle form submissions. The endpoint should accept JSON and respond with success or error messages.
   - Create a model for the form data and implement basic validation.
   - Use secure coding practices to handle the submitted data.

3. **Testing**
   - Write unit tests for both the front-end and back-end components you create.

## Technical Specifications
- **Front-End:**
  - React (preferably using functional components and hooks)
  - Use CSS for styling (you can use a CSS framework if desired)
  - Ensure the application is responsive

- **Back-End:**
  - Ruby on Rails
  - Use SQLite for the database (or any database of your choice)
  - Implement RESTful API practices

## Evaluation Criteria
- **Code Quality:** Clean, readable, and maintainable code.
- **Functionality:** The application meets all specified requirements and passes all tests.
- **Accessibility:** The form is accessible and compliant with WCAG standards.
- **Creativity:** Innovative approaches to solving the problem are encouraged.

## Submission Instructions
1. Fork the provided starter repository from GitHub.
2. Implement the features as specified, fixing any bugs you encounter.
3. Write tests to cover your code.
4. Once completed, submit a pull request to the original repository with a brief description of your changes.

## Starter Code Files

### 1. `form_app.rb` (Ruby on Rails)
```ruby
class FormAppController < ApplicationController
  def submit
    user_data = params.require(:user).permit(:name, :email, :phone)
    # Bug: Uncomment the next line to save to the database
    # User.create(user_data)
    render json: { message: 'Submission successful!' }
  rescue ActionController::ParameterMissing
    render json: { error: 'Invalid parameters!' }, status: :unprocessable_entity
  end
end
```

### 2. `Form.js` (React)
```javascript
import React, { useState } from 'react';

const Form = () => {
  const [formData, setFormData] = useState({ name: '', email: '', phone: '' });
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const validate = () => {
    const newErrors = {};
    if (!formData.name) newErrors.name = 'Name is required';
    if (!formData.email.match(/^\S+@\S+\.\S+$/)) newErrors.email = 'Email is invalid';
    if (!formData.phone.match(/^\d+$/)) newErrors.phone = 'Phone number must be numeric';
    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    if (!validate()) return;

    // Bug: Add your fetch call to the API here
    // await fetch('/api/submit', { method: 'POST', body: JSON.stringify(formData) });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" name="name" placeholder="Name" onChange={handleChange} />
      {errors.name && <span>{errors.name}</span>}
      <input type="email" name="email" placeholder="Email" onChange={handleChange} />
      {errors.email && <span>{errors.email}</span>}
      <input type="text" name="phone" placeholder="Phone" onChange={handleChange} />
      {errors.phone && <span>{errors.phone}</span>}
      <button type="submit">Submit</button>
    </form>
  );
};

export default Form;
```

### 3. `routes.rb` (Ruby on Rails)
```ruby
Rails.application.routes.draw do
  post '/api/submit', to: 'form_app#submit'
  # Bug: Uncomment the next line to add a root path
  # root 'form_app#index'
end
```

### 4. `form_app_test.rb` (RSpec for Rails)
```ruby
require 'rails_helper'

RSpec.describe FormAppController, type: :controller do
  describe "POST #submit" do
    it "returns success when valid parameters are provided" do
      post :submit, params: { user: { name: 'John Doe', email: 'john@example.com', phone: '1234567890' } }
      expect(response).to have_http_status(:success)
    end

    it "returns an error when parameters are missing" do
      post :submit, params: {}
      expect(response).to have_http_status(:unprocessable_entity)
    end
  end
end
```

Good luck with your coding challenge, Josh! We are excited to see what you come up with.
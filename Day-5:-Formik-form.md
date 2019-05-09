```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';

import * as serviceWorker from './serviceWorker';
import { withFormik, Form, Field } from 'formik';
import Yup from 'yup';


function App({values}) {
    //This values contains all the values from the inputs. We can use this to render data from the input
    console.log(values)
    return (
      <Form >
        <h1>Formik</h1>
        <Field  type='email'  name='email' placeholder='Email'/>

            <Field type='password'  name='password' placeholder='Password'/>
              
              <label>
                <Field type='checkbox'  name='newsletter' checked = {values.newsletter}/>
                 Join our Newsletter
            </label>

            <Field  component='select' name='plan'>
              <option value='free'> Free</option>
              <option value='premium'> premium</option>
  
            </Field>
                    <button>Submit</button>
      </Form>
    );
  }

  const FormikApp = withFormik({
     //Creating initial values
     mapPropsToValues({email, password, newsletter, plan}) {
         //You can destructure all the props thus all the props pass in
         //mapPropsToValues accepts argument and this represent all the props we pass to this HOC
         console.log('Map', email)
         return {
           //input names// These are the props we are passing to our component so we have to use the functions formik gave us. Go to the app and destructure. The values props gives the values from the field
           email: email || '',
           password: password || '',
           newsletter: newsletter || true,
           plan: plan || 'free'
         }
     },
     //Creating handlesubmit
     //The argument contains all our input values
     handleSubmit(values) {
         //we can make request from here or calling action from redux
        console.log(values)
     }
  })(App)


ReactDOM.render(<FormikApp  email='atom@gmail.com'/>, document.getElementById('root'));














```
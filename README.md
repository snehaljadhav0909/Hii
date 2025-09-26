import streamlit as st
import pickle
st.markdown(
    "<marquee behavior='scroll' direction='left' style='color:black; background-color:skyblue; font-size:50px;'>🏥 Health Insurance Premium Prediction 💰</marquee>",
    unsafe_allow_html=True
)
age=st.slider("Select your age", 0, 100, 25,) 
bmi=st.number_input('BMI:')
children=st.number_input('Number of children')
gender=st.radio("Select Gender", ["Male", "Female"])
smoker=st.radio("Do you smoke?",["YES", "NO"])
model=pickle.load(open('model.pkl','rb'))
if st.button("🔮 Click here to Predict"):
    gender=0 if gender.upper()=="MALE" else 1
    smoker=0 if smoker.upper()=="NO" else 1
    q=[[age,bmi,children,gender,smoker]]
    yp=str(round(model.predict(q)[0],2))
    st.markdown(
    f"<h2 style='color:green; text-align:center;'>💰 Your Premium is: {yp}</h2>",
    unsafe_allow_html=True

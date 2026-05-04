import streamlit as st
import plotly.express as px
import pandas as pd
from datetime import datetime

st.set_page_config(page_title="Contact Form", page_icon="📬", layout="centered")

st.title("📬 Contact Form")
st.markdown("---")

# --- FORM SECTION ---
name = st.text_input("👤 Enter Your Name")
contact = st.text_input("📞 Enter Your Contact No")
email = st.text_input("📧 Enter Your Email ID")
subject = st.selectbox("📌 Subject", ["General Inquiry", "Job Opportunity", "Collaboration", "Other"])
details = st.text_area("📝 Enter Your Message", height=150)
rating = st.slider("⭐ Rate your experience", 1, 5, 3)
st.write(f"Your rating: {'⭐' * rating}")

if st.button("🚀 Submit"):
    if not name or not email or not details:
        st.error("⚠️ Please fill all required fields!")
    else:
        st.success("✅ Form Submitted Successfully!")
        st.balloons()
        st.write("**Name:**", name)
        st.write("**Contact:**", contact)
        st.write("**Email:**", email)
        st.write("**Subject:**", subject)
        st.write("**Message:**", details)
        st.write("**Rating:**", '⭐' * rating)
        st.write("**Submitted at:**", datetime.now().strftime("%d-%m-%Y %H:%M"))

st.markdown("---")

# --- GRAPH SECTION ---
st.subheader("📊 Submission Analytics")
data = {"Fields": ["Name", "Email", "Contact", "Message"],
        "Completion %": [100, 85, 70, 90]}
df = pd.DataFrame(data)
fig = px.bar(df, x="Fields", y="Completion %", 
             title="Form Completion Rate",
             color="Fields")
st.plotly_chart(fig)

st.markdown("---")

# --- CHAT SECTION ---
st.subheader("💬 Chat with us")
if "messages" not in st.session_state:
    st.session_state.messages = []

for msg in st.session_state.messages:
    st.write(msg)

chat_input = st.text_input("Type your message here...")
if st.button("Send 📨"):
    if chat_input:
        st.session_state.messages.append(f"🧑 You: {chat_input}")
        st.session_state.messages.append("🤖 Bot: Thanks for reaching out! We'll get back to you soon 😊")
        st.rerun()

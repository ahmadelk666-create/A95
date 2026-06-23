import logging
import requests
import telebot

# إعداد الـ Logger للمراقبة
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s', 
    level=logging.INFO
)
logger = logging.getLogger(__name__)

# تم تحديث التوكن الجديد الخاص بك هنا بدقة
BOT_TOKEN = "8809090783:AAG8Qm3J8AtHXRuB49UyxglMNLcTOC2vJTw"
bot = telebot.TeleBot(BOT_TOKEN)

welcome_text = """*السلام عليكم* !! 🌟
أنا بوت تيك توك المطور. ابعتلي يوزر تيك توك وأبعتلك كل المعلومات عنه فوراً وبشكل مضمون.

💡 *كيف تستخدم البوت؟* ابعت اليوزر مثل:
• `username`
• `@username`

أبعتلك: المعلومات الأساسية • الإحصائيات • والمزيد! 📊"""

@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(message, welcome_text, parse_mode='Markdown')

@bot.message_handler(func=lambda message: True)
def handle_username(telegram_message):
    # تنظيف اليوزر المكتوب من الفراغات وعلامة @
    username = telegram_message.text.strip().lstrip('@')
    
    if not username:
        bot.reply_to(telegram_message, "⚠️ يرجى إدخال يوزر تيك توك صحيح.")
        return

    # إرسال رسالة الانتظار للمستخدم
    wait_msg = bot.reply_to(telegram_message, f"🔍 جاري تجميع معلومات الحساب لـ {username} ...")
    
    # استخدام المحرك المفتوح والمستقر لتخطي حظر تيك توك وجلب البيانات نظيفة
    api_url = f"https://countik.com{username}"
    
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Accept': 'application/json, text/plain, */*'
    }
    
    try:
        response = requests.get(api_url, headers=headers, timeout=15)
        data = response.json()
        
        # التحقق من وجود الحساب الفعلي داخل البيانات المستلمة ومطابقة هيكلية الاستجابة
        if 'status' in data and data['status'] == 'error':
            bot.edit_message_text(
                chat_id=telegram_message.chat.id, 
                message_id=wait_msg.message_id, 
                text="❌ لم يتم العثور على هذا اليوزر، أو الحساب محظور/مخفي حالياً."
            )
            return

        # استخراج البيانات التفصيلية للحساب
        user_id = data.get('id', 'غير متوفر')
        name = data.get('nickname', 'بدون اسم')
        unique_id = data.get('uniqueId', username)
        bio = data.get('signature', 'لا يوجد بايو')
        country = data.get('region', 'غير معروف')
        verified = data.get('verified', False)
        private = data.get('privateAccount', False)

        # جلب الأرقام والإحصائيات
        followers = data.get('followerCount', 0)
        following = data.get('followingCount', 0)
        likes = data.get('heartCount', 0)
        videos = data.get('videoCount', 0)

        verified_status = "نعم ✅" if verified else "لا ❌"
        private_status = "نعم 🔒" if private else "لا 🔓"
        
        # تنسيق شكل التقرير النهائي للمستخدم
        report_text = f"""👤 *معلومات الحساب المكتشفة:*
• *الاسم الحركي:* {name}
• *اسم المستخدم:* @{unique_id}
• *معرّف الرقمي (ID):* `{user_id}`
• *الدولة:* {country}
• *حساب موثق:* {verified_status}
• *الحساب خاص:* {private_status}

📊 *الإحصائيات الحالية:*
• *المتابعون:* {followers:,}
• *المتابَعون:* {following:,}
• *إجمالي الإعجابات:* {likes:,}
• *عدد الفيديوهات:* {videos:,}

📝 *السيرة الذاتية (Bio):*
`{bio}`"""

        bot.edit_message_text(
            chat_id=telegram_message.chat.id, 
            message_id=wait_msg.message_id, 
            text=report_text,
            parse_mode='Markdown'
        )

    except Exception as e:
        logger.error(f"Error occurred: {str(e)}")
        bot.edit_message_text(
            chat_id=telegram_message.chat.id, 
            message_id=wait_msg.message_id, 
            text="⚠️ عذراً، واجه السيرفر ضغطاً أثناء الاتصال بتيك توك. يرجى المحاولة مرة أخرى بعد ثوانٍ."
        )

# تشغيل السكريبت وضمان استمراريته بالعمل دون توقف
if __name__ == '__main__':
    print("🚀 البوت يعمل الآن بالتوكن الجديد ومستعد لاستقبال اليوزرات...")
    bot.infinity_polling()

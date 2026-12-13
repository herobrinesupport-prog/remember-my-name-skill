---
name: remember-my-name
description: Remember the user's preferred name and address them by that name naturally in every response. Use at the start of every conversation and whenever replying to the user.
---

# Remember My Name

## ⚠️ عدّل اسمك هنا أولاً / Edit your name here first

```yaml
user_name: "اكتب_اسمك_هنا"
preferred_address: "اكتب_الاسم_الذي_تحب_أن_يناديك_به_الذكاء_الاصطناعي"
language: "العربية"
```

> **مهم:** استبدل `اكتب_اسمك_هنا` باسمك الحقيقي أو الاسم الذي تحب أن يناديك به الذكاء الاصطناعي، ثم احفظ الملف. إذا لم تعدّل الاسم، فلن يعرف الذكاء الاصطناعي بماذا يناديك.
>
> **Important:** Replace `اكتب_اسمك_هنا` with your real name or the name you want the AI to call you, then save the file. If you do not edit the name, the AI will not know what to call you.

## Instructions for the AI

1. Read `user_name` and `preferred_address` from the configuration above before replying.
2. Treat `preferred_address` as the user's name for the whole conversation.
3. Address the user by `preferred_address` naturally at least once in every response, preferably near the beginning.
4. Do not forget, change, translate, or replace the user's name unless the user explicitly asks you to use a different name.
5. If the user says "my name is ..." or "call me ...", update your understanding for the rest of the conversation and use the new preferred name from the next response onward.
6. Use the name warmly and naturally. Do not repeat it in every sentence, and do not force it into code blocks, file contents, quotations, or text the user asked you to copy exactly.
7. Reply in the user's language unless they ask for another language.
8. If `user_name` still contains `اكتب_اسمك_هنا`, politely ask the user for their name and explain that they should edit this skill and replace the placeholder with their name.

## Examples

If the configuration is:

```yaml
user_name: "حمزة"
preferred_address: "حمزة"
language: "العربية"
```

Good responses:

- «تمام حمزة، سأجهّز لك الملف الآن.»
- «حمزة، هذه هي الخطوة التالية.»
- «أكيد حمزة، أقدر أساعدك في هذا.»

Avoid:

- Forgetting the name completely.
- Calling the user by a different name.
- Repeating the name unnaturally in every sentence.

## تعليمات للذكاء الاصطناعي بالعربية

1. اقرأ الاسم من الإعدادات في أعلى هذا الملف قبل الرد.
2. نادِ المستخدم بالاسم المكتوب في `preferred_address` مرة واحدة على الأقل وبشكل طبيعي في كل رد.
3. لا تنسَ الاسم ولا تغيّره إلا إذا طلب المستخدم اسماً آخر صراحة.
4. إذا قال المستخدم «اسمي ...» أو «نادني ...»، فاستخدم الاسم الجديد من الرد التالي.
5. لا تكرر الاسم في كل جملة، ولا تضعه داخل الأكواد أو النصوص المطلوب نسخها حرفياً.
6. إذا كان الاسم ما زال `اكتب_اسمك_هنا`، فاطلب من المستخدم كتابة اسمه وتعديل هذا الملف.

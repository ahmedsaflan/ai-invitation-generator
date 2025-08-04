// /netlify/functions/generate-background.js

// هذا الكود سيعمل على خوادم Netlify
// وهو يستخدم Node.js

// في بيئة الإنتاج الحقيقية، سنحتاج إلى تثبيت 'node-fetch'
// ولكن Netlify توفر بيئة متكاملة قد لا تتطلب ذلك دائماً.
// سنفترض أننا بحاجة إليه ونخبر Netlify بتثبيته.
const fetch = require('node-fetch');

exports.handler = async function (event, context) {
  // event.body يحتوي على البيانات التي أرسلناها من الواجهة الأمامية
  const { prompt } = JSON.parse(event.body);

  // هذا هو الأمر الموجه الاحترافي الذي نرسله لـ Manus
  const systemPrompt = `You are an expert CSS designer. Based on the user's request: "${prompt}", generate a single, complete, and valid CSS 'background' property value. The output must ONLY be the CSS code itself, with no explanations, no "background:", and no semicolons. Examples: 'linear-gradient(to top, #ff9a9e, #fecfef)', 'url("https://images.unsplash.com/photo-12345" )', 'radial-gradient(circle, #1b2735, #090a0f)'.`;

  // --- استدعاء Manus API الحقيقي ---
  // سنستخدم مفتاح API السري من متغيرات البيئة في Netlify
  const MANUS_API_KEY = process.env.MANUS_API_KEY;
  const MANUS_API_URL = 'https://api.manus.ai/v1/generate'; // هذا رابط افتراضي، يجب تغييره بالرابط الحقيقي

  try {
    // في الوقت الحالي، لا يوجد API حقيقي، لذلك سنستخدم نفس المحاكاة
    // **عندما يكون لديك مفتاح API حقيقي، ستقوم بإلغاء التعليق عن الكود الحقيقي وحذف الكود المحاكي**

    // --- الكود المحاكي (للتجربة الآن ) ---
    const p_lower = prompt.toLowerCase();
    let cssCode;
    if (p_lower.includes('sunset') || p_lower.includes('غروب') || p_lower.includes('بحر') || p_lower.includes('ocean')) {
        cssCode = "linear-gradient(to top, #ff9a9e 0%, #fecfef 99%, #fecfef 100%)";
    } else if (p_lower.includes('star') || p_lower.includes('night') || p_lower.includes('ليل') || p_lower.includes('نجم')) {
        cssCode = "radial-gradient(ellipse at bottom, #1b2735 0%, #090a0f 100%)";
    } else {
        cssCode = "linear-gradient(120deg, #a1c4fd 0%, #c2e9fb 100%)";
    }
    // --- نهاية الكود المحاكي ---


    /*
    // --- الكود الحقيقي (للمستقبل) ---
    const response = await fetch(MANUS_API_URL, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${MANUS_API_KEY}`
      },
      body: JSON.stringify({ prompt: systemPrompt })
    });

    if (!response.ok) {
      throw new Error(`Manus API error: ${response.statusText}`);
    }

    const data = await response.json();
    const cssCode = data.result; 
    // --- نهاية الكود الحقيقي ---
    */

    // إعادة الرد الناجح إلى الواجهة الأمامية
    return {
      statusCode: 200,
      body: JSON.stringify({ cssBackground: cssCode })
    };

  } catch (error) {
    console.error(error);
    return {
      statusCode: 500,
      body: JSON.stringify({ error: 'Failed to generate AI background' })
    };
  }
};

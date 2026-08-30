const story = {
  s1Title: '편지당? 💌',
  s1Text: '봉투 눌러서 열엉',
  s2Title: '안뇽! 💗',
  s2Text: '경령운니!',
  s2Hint: '하트를 눌러봥 💕',
  s3Title: '나 사랑하쥐?? 🥺',
  s4Title: '헤헷 나더 경령운니 사랑해 ❤️',
  s4Text: '경령운니 사랑햄',
  s4Hint: '하트를 눌러 💗',
  s5MainText: '경령운니 요즘 뭐뭐해',
  s5SubText: '하트 눌러봐랏',
  s5Note: '눌러랏ㅡㅡ ',
  s6Title: '히힣!',
  s6Text: '할말은없엉ㅎㅎ 그냥 사랑한다고 전하고 싶더라구 사랑햄💗',
};

const screens = document.querySelectorAll('.screen');

function applyStory() {
  const map = {
    s1Title: story.s1Title,
    s1Text: story.s1Text,
    s2Title: story.s2Title,
    s2Text: story.s2Text,
    s2Hint: story.s2Hint,
    s3Title: story.s3Title,
    s4Title: story.s4Title,
    s4Text: story.s4Text,
    s4Hint: story.s4Hint,
    s5MainText: story.s5MainText,
    s5SubText: story.s5SubText,
    s5Note: story.s5Note,
    s6Title: story.s6Title,
    s6Text: story.s6Text,
  };

  Object.entries(map).forEach(([id, value]) => {
    const element = document.getElementById(id);
    if (element) {
      element.textContent = value;
    }
  });
}

function show(n) {
  screens.forEach((screen) => screen.classList.remove('active', 'fade'));
  const target = document.getElementById(`s${n}`);
  if (target) {
    target.classList.add('active', 'fade');
  }
}

applyStory();

const envelope = document.getElementById('envelope');
if (envelope) {
  envelope.addEventListener('click', () => {
    envelope.classList.add('opened');
    setTimeout(() => show(2), 800);
    burst();
  });

  envelope.addEventListener('keydown', (event) => {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      envelope.click();
    }
  });
}

const go3Button = document.getElementById('go3');
if (go3Button) {
  go3Button.onclick = () => {
    show(3);
    burst();
  };
}

const yes = document.getElementById('yes');
const no = document.getElementById('no');
const hint = document.getElementById('hint');

let scale = 1;
let noClicks = 0;

if (no && yes && hint) {
  no.addEventListener('click', () => {
    noClicks += 1;
    scale = Math.min(scale + 0.35, 4.8);

    yes.style.transform = `translateX(-50%) scale(${scale})`;
    yes.style.left = '50%';
    yes.style.top = `${Math.max(55 - noClicks * 6, 0)}px`;

    const shrink = Math.max(1 - noClicks * 0.17, 0);
    no.style.transform = `translateX(5%) scale(${shrink})`;
    no.style.opacity = shrink;
    no.style.left = `${50 + Math.sin(noClicks * 1.8) * 20}%`;

    const messages = [
      '진짜 아니라고?? 😭',
      '한 번만 다시 생각해봐...',
      '응! 버튼이 커지고 있잖아 👀',
      '이제 거의 응밖에 안 보이지? 😂',
      '자연스럽게 응을 눌러보자 ❤️',
    ];

    hint.textContent = messages[Math.min(noClicks - 1, messages.length - 1)];

    if (shrink <= 0.05) {
      no.style.pointerEvents = 'none';
      no.style.display = 'none';
    }
  });

  yes.addEventListener('click', () => {
    show(4);
    burst();
  });
}

const go5Button = document.getElementById('go5');
if (go5Button) {
  go5Button.onclick = () => {
    show(5);
    burst();
  };
}

const go6Button = document.getElementById('go6');
if (go6Button) {
  go6Button.onclick = () => {
    show(6);
    burst();
  };
}

function burst() {
  for (let i = 0; i < 18; i += 1) {
    const heart = document.createElement('div');
    heart.textContent = Math.random() > 0.25 ? '♥' : '✦';
    heart.style.position = 'fixed';
    heart.style.left = '50%';
    heart.style.top = '50%';
    heart.style.zIndex = '30';
    heart.style.fontSize = `${12 + Math.random() * 22}px`;
    heart.style.color = ['#d65379', '#e98aa5', '#b85a78'][Math.floor(Math.random() * 3)];
    document.body.appendChild(하트);

    const x = Math.random() * 380 - 190;
    const y = Math.random() * 320 - 180;

    if (heart.animate) {
      heart.animate(
        [
          { transform: 'translate(-50%, -50%) scale(.3)', opacity: 1 },
          { transform: `translate(${x}px, ${y}px) scale(1.2)`, opacity: 0 },
        ],
        { duration: 900 + Math.random() * 800, easing: 'ease-out' }
      ).onfinish = () => heart.remove();
    }
  }
}

const bg = document.getElementById('bg');
if (bg) {
  for (let i = 0; i < 14; i += 1) {
    const heart = document.createElement('div');
    heart.className = 'float-heart';
    heart.textContent = '♥';
    heart.style.left = `${Math.random() * 100}vw`;
    heart.style.fontSize = `${12 + Math.random() * 18}px`;
    heart.style.animationDuration = `${6 + Math.random() * 7}s`;
    heart.style.animationDelay = `${-Math.random() * 10}s`;
    bg.appendChild(하트);
  }

      

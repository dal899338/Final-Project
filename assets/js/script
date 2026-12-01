// Main Elements 
  const basketBtn = document.getElementById('basket-btn'); 
  const basketImg = document.getElementById('basket'); 
  const foodRow = document.getElementById('food-row');
  const instruction = document.getElementById('instruction');

  const appleBtn = document.getElementById('apple-btn');
  const appleImg = document.getElementById('apple-img');

  const bananaBtn = document.getElementById('banana-btn');
  const juiceboxBtn = document.getElementById('juicebox-btn');

  let isOpen = false;
  let appleBites = 0;

// Audio
  const munchSound = new Audio('assets/audio/munch.m4a');
  const slurpSound = new Audio('assets/audio/slurp.m4a');

// Basket Toggle for Mouse and Keyboard
  basketBtn.addEventListener('click', () => {
    isOpen = !isOpen;

    if (isOpen) {
      basketImg.src = 'assets/img/basket-open.png';
      foodRow.classList.remove('hidden');
      instruction.textContent = 'Enjoy! (Click food to eat, or basket to close)';
  } 
    else {
      basketImg.src = 'assets/img/basket-closed.png';
      foodRow.classList.add('hidden');
      instruction.textContent = 'Click or Tab to open the basket!';
    
// Reset Apple
    appleBtn.classList.remove('eaten');
    appleImg.src = 'assets/img/apple.png'; 
    appleBites = 0;

// Reset Banana & Juicebox
    bananaBtn.classList.remove('eaten');
    juiceboxBtn.classList.remove('eaten');
  }
});

// Apple Bite
  appleBtn.addEventListener('click', () => {
    appleBites++; 
    munchSound.currentTime = 0;
    munchSound.play();

    if (appleBites === 1) {
      appleImg.src = 'assets/img/apple-half.png';
  } else if (appleBites === 2) {
      appleBtn.classList.add('eaten');
  }
});

// Banana Bite
  bananaBtn.addEventListener('click', () => {
    munchSound.currentTime = 0;
    munchSound.play();
    bananaBtn.classList.add('eaten');
});

// Juicebox Bite
  juiceboxBtn.addEventListener('click', () => {
    slurpSound.currentTime = 0;
    slurpSound.play();
    juiceboxBtn.classList.add('eaten');
});

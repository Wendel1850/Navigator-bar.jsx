# Navigator-bar.jsx
// Adicionar funcionalidade à barra de navegação, como destacar o item ativo
const navbarItems = document.querySelectorAll('.navbar li');

navbarItems.forEach(item => {
  item.addEventListener('click', () => {
    navbarItems.forEach(item => item.classList.remove('active'));
    item.classList.add('active');
  });
});

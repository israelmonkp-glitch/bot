client.on('interactionCreate', async interaction => {
  if (!interaction.isChatInputCommand()) return;

  const id = interaction.user.id;
  let user = data[id] || { today: 0, record: 0 };

  if (active[id]) {
    const tempoAtual = Date.now() - active[id];
    user = {
      today: user.today + tempoAtual,
      record: user.record
    };
  }

  if (interaction.commandName === 'call' || interaction.commandName === 'nata') {

    await interaction.deferReply();

    await interaction.editReply(
      `⏱️ Hoje: ${format(user.today)}\n🏆 Recorde: ${format(user.record)}`
    );
  }
});

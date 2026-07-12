# site
Site da clinica desenvolva mente


export default function DesenvolvaMenteWebsite() {
  return (
    <div className='min-h-screen bg-white text-slate-800'>
      <header className='bg-[#2F0A6D] text-white sticky top-0 z-50'>
        <div className='max-w-7xl mx-auto px-6 py-4 flex justify-between items-center'>
          <div>
            <h1 className='font-bold text-2xl'>Clínica Terapêutica Desenvolva Mente</h1>
            <p>Fabiana Fernandes • CRP 10/07598</p>
          </div>
          <nav className='flex gap-5 text-sm'>
            <a href='#sobre'>Sobre</a>
            <a href='#equipe'>Equipe</a>
            <a href='#servicos'>Serviços</a>
            <a href='#contato'>Contato</a>
          </nav>
        </div>
      </header>


      <section className='bg-gradient-to-r from-[#2F0A6D] to-[#6A0DAD] text-white py-24'>
        <div className='max-w-6xl mx-auto px-6 text-center'>
          <h2 className='text-5xl font-bold mb-6'>Desenvolvimento, acolhimento e transformação para todas as fases da vida</h2>
          <p className='max-w-4xl mx-auto text-lg'>A Clínica Terapêutica Desenvolva Mente nasceu do propósito de oferecer atendimento especializado e humanizado para crianças, adolescentes e jovens adultos, com foco no neurodesenvolvimento, psicoterapia, avaliação neuropsicológica e cuidado multidisciplinar. Nossa equipe reúne profissionais comprometidos com o desenvolvimento cognitivo, emocional e comportamental de cada paciente.</p>
          <a href='https://wa.me/5594992315144' className='inline-block mt-8 bg-green-500 px-8 py-3 rounded-2xl font-semibold'>Agende pelo WhatsApp</a>
        </div>
      </section>


      <section id='sobre' className='max-w-6xl mx-auto py-20 px-6'>
        <h2 className='text-3xl font-bold mb-6 text-[#2F0A6D]'>Sobre a Clínica</h2>
        <p>A Desenvolva Mente iniciou suas atividades em setembro de 2023 e atualmente oferece atendimento em psicologia, neuropsicologia, fonoaudiologia, terapia ocupacional, psicopedagogia e nutrição. A identidade da marca representa crescimento, cognição e transformação por meio do cérebro, da árvore e das borboletas presentes na logomarca.</p>
      </section>

      <section id='equipe' className='bg-slate-50 py-20 px-6'>
        <div className='max-w-7xl mx-auto'>
          <h2 className='text-3xl font-bold text-center mb-10'>Nossa Equipe</h2>
          <div className='grid md:grid-cols-4 gap-6'>
            <div className='bg-white p-6 rounded-3xl shadow'><h3>Fabiana Fernandes</h3><p>Psicóloga e Neuropsicóloga</p></div>
            <div className='bg-white p-6 rounded-3xl shadow'><h3>Giovana Kedima Araújo Silva</h3><p>Psicóloga • CRP 10/11905</p></div>
            <div className='bg-white p-6 rounded-3xl shadow'><h3>Raquel Souza</h3><p>Psicóloga Clínica</p></div>
            <div className='bg-white p-6 rounded-3xl shadow'><h3>Tulema Guimarães</h3><p>Fonoaudióloga</p></div>
          </div>
        </div>
      </section>


      <section id='servicos' className='max-w-6xl mx-auto py-20 px-6 grid md:grid-cols-3 gap-6'>
        <div className='bg-white shadow rounded-3xl p-6'>Psicoterapia</div>
        <div className='bg-white shadow rounded-3xl p-6'>Avaliação Neuropsicológica</div>
        <div className='bg-white shadow rounded-3xl p-6'>Atendimento Multidisciplinar</div>
      </section>


      <section className='bg-[#F7F4FC] py-20 px-6'>
        <div className='max-w-6xl mx-auto'>
          <h2 className='text-3xl font-bold text-center mb-8'>Galeria da Clínica</h2>
          <p className='text-center'>Área preparada para inserir as fotos da fachada, recepção, consultórios e ambientes terapêuticos enviados posteriormente.</p>
        </div>
      </section>


      <section className='py-20 px-6 bg-white'>
        <div className='max-w-5xl mx-auto text-center'>
          <h2 className='text-3xl font-bold mb-6'>Blog e Conteúdo</h2>
          <p>Publicações sobre ansiedade, desenvolvimento infantil, autismo, neuropsicologia, saúde mental e qualidade de vida.</p>
        </div>
      </section>

      <section id='contato' className='max-w-6xl mx-auto py-20 px-6'>
        <h2 className='text-3xl font-bold mb-6'>Contato</h2>
        <p>WhatsApp: (94) 99231-5144</p>
        <p>E-mail: contato@clinicadesenvolvamente.com.br</p>
        <p>Rua B, 1790 (antigo 658), Cidade Nova, Parauapebas/PA</p>
        <p>Instagram: @clinicadesenvolvamente</p>
        <p>Atendimento presencial e online.</p>
      </section>
    </div>
  )
}

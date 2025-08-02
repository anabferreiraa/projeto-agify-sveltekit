<script>

</script>

<main>
	<div class="input-wrapper">
		<label for="nameValue">Digite um nome</label>
		<input
			type="text"
			id="userName"
			placeholder="Seu primeiro nome"
		/>
	</div>

	<div class="api-loading">
		<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200">
			<circle fill="#3c1c0c" stroke="#3c1c0c" stroke-width="15" r="15" cx="40" cy="100">
				<animate
					attributeName="opacity"
					calcMode="spline"
					dur="2"
					values="1;0;1;"
					keySplines=".5 0 .5 1;.5 0 .5 1"
					repeatCount="indefinite"
					begin="-.4"
				></animate>
			</circle>
			<circle fill="#3c1c0c" stroke="#3c1c0c" stroke-width="15" r="15" cx="100" cy="100">
				<animate
					attributeName="opacity"
					calcMode="spline"
					dur="2"
					values="1;0;1;"
					keySplines=".5 0 .5 1;.5 0 .5 1"
					repeatCount="indefinite"
					begin="-.2"
				></animate>
			</circle>
			<circle fill="#3c1c0c" stroke="#3c1c0c" stroke-width="15" r="15" cx="160" cy="100">
				<animate
					attributeName="opacity"
					calcMode="spline"
					dur="2"
					values="1;0;1;"
					keySplines=".5 0 .5 1;.5 0 .5 1"
					repeatCount="indefinite"
					begin="0"
				></animate>
			</circle>
		</svg>
		<p>Buscando...</p>
	</div>

	<div class="api-responses">
		<h2>Resultado para: </h2>
		<span class="api-response-name"></span>
		<h2>A idade estimada é:</h2>
		<span class="api-response-age"></span>
		<h2>Está estimativa foi baseada em:</h2>
		<span class="api-response-count"></span>
	</div>

	<div class="api-error">
		<h2>Erro ao buscar dados da API</h2>
	</div>

	<div class="invalid-user-input-error">
		<h2>Digite um nome valido</h2>
	</div>

	<div class="animated-actions">
		<img class="animated-action" src="/images/starting.png" alt="" />
	</div>
</main>

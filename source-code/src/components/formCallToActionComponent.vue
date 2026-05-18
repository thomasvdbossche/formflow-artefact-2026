<template>
	<div class='content-wrapper'>
		<LoadingComponent v-if="loading" :message="loadingMessage"/>
		<p>
			Enter the link to the event page or website with the course information below.<br/> Our AI analyses the content and gives you suggestions for the fields so you can fill them in easily.
		</p>

		<InputFieldTextComponent v-show="!showInputFieldPlainText" id='courseUrl' label='Link to the event page or website with the course information' :modelValue="courseUrl" @update:modelValue="courseUrl = $event;" :error="courseUrlError" required className='cta' :placeholder="'https://www.eventpage.com/course-information'"></InputFieldTextComponent>

		<InputFieldTextareaComponent v-show="showInputFieldPlainText" id='coursePlainText' label='Paste all course information below' :modelValue="coursePlainText" @update:modelValue="coursePlainText = $event;" :error="coursePlainTextError" :placeholder="'Paste all course information here'" required className='cta'></InputFieldTextareaComponent>
		
		<div class="checkbox" v-if="showCheckboxInputfieldPlainText">
			<input id="checkboxInputfieldPlainText" type='checkbox' v-model="checkboxInputfieldPlainText" />
			<label for="checkboxInputfieldPlainText" id="checkboxInputfieldPlainText">I prefer to provide the course information as text.</label>
		</div>
		
		<div>
			<button v-if="currentHandler" ref="submitButton" @click="currentHandler" class="btn">Continue with AI suggestions</button>
			<button @click="handleDecline()" class="secondary">Continue without AI suggestions</button>
		</div>
	</div>

</template>

<script setup lang='ts'>
import { onMounted, ref, watch } from 'vue';
import InputFieldTextComponent from './InputFieldTextComponent.vue';
import InputFieldTextareaComponent from './InputFieldTextareaComponent.vue';
import LoadingComponent from './LoadingComponent.vue';
import { useOpenaiResponseStore } from '@/stores/openaiResponseStore';
import { validationRules } from '@/utils';
import { useToast } from 'vue-toast-notification';

import { functions } from '@/firebase/firebase-config' 
import { httpsCallable } from 'firebase/functions';
import type { OpenAiResponse } from '@/typings';

const props = defineProps<{ autofill: boolean }>();
const emits = defineEmits(['handleSubmit']);
const toast = useToast();

const openaiResponseStore = useOpenaiResponseStore();

const courseUrl = ref<string>('');
const courseUrlError = ref<string | null>(null);

const checkboxInputfieldPlainText = ref <boolean>(false);
const coursePlainText = ref<string>('');
const coursePlainTextError = ref<string>('');

const showCheckboxInputfieldPlainText = ref<boolean>(true);
const showInputFieldPlainText = ref<boolean>(false);
const loading = ref<boolean>(false);
const loadingMessage = ref<string>('');

const currentHandler = ref<EventListener | null>(null);


onMounted(() => {
	currentHandler.value = handleSubmitUrl;
});

watch(checkboxInputfieldPlainText, () => {
	if (checkboxInputfieldPlainText.value) {
		showInputFieldPlainText.value = true;
		currentHandler.value = handleSubmitPlainText;
	} else {
		showInputFieldPlainText.value = false;
		currentHandler.value = handleSubmitUrl;
	}
});

const handleDecline = () => {
	emits('handleSubmit');
}

const handleSubmitUrl = () => {
	if (!courseUrl.value) {
		courseUrlError.value = 'Please enter the link to the event page or website with course information.';
		return;
	}
	courseUrlError.value = validationRules.url(courseUrl.value);

	if (courseUrlError.value) {
		return;
	}
	
	scrapeContent();
}

const handleSubmitPlainText = () => {
	if (!coursePlainText.value) {
		coursePlainTextError.value = 'Please provide all course information.';
		return;
	}

	sendContentToOpenai(coursePlainText.value);
}

const scrapeContent = async () => {
	try {
		loading.value = true;
		loadingMessage.value = 'Please wait, we are fetching the website content...';
		const response = await fetch(`https://anonymous-scraper.example.com/scrape?url=${courseUrl.value}`);
		if (!response.ok) {
			const errorDetails = await response.json();
			throw new Error(errorDetails.detail);
		}

		const content = await response.json();
		await sendContentToOpenai(content.content);
		
	} catch (error: any) {
		loading.value = false;
		toast.info('The website does not allow scraping the content. Please visit the link yourself, copy the content, and paste it below.', {
			position: 'top',
			duration: 10000,
			dismissible: true
		});
		showCheckboxInputfieldPlainText.value = false;
		showInputFieldPlainText.value = true;
		currentHandler.value = handleSubmitPlainText;
	}
}

const sendContentToOpenai = async (plainText: string) => {
	if (plainText.trim()) {
		try {
			loading.value = true;
			loadingMessage.value = 'We are analysing your course information...';
			
			setTimeout(() => {
				loadingMessage.value = 'Almost there...';
			}, 15000);

			const analyseContent = httpsCallable(functions, 'analysecontent');
			const response = await analyseContent({ content: plainText, language: 'en' });

			if (response) {
				openaiResponseStore.setOpenaiResponse(response.data as OpenAiResponse);

				const toastText = props.autofill ? 'The form has been auto-filled with AI suggestions. Review the details carefully and adjust anything that is incorrect.' : 'AI suggestions are available! Click a field to get a suggestion. Always review them, as AI can provide incorrect information.';
				toast.info(toastText, {
					position: 'top',
					duration: 10000,
					dismissible: true
				});
			}

			loading.value = false;
			emits('handleSubmit');

		} catch (error: any) {
			loading.value = false;
			toast.error('Something went wrong analysing your course information. AI suggestions are not available.', {
				position: 'top',
				duration: 5000,
				dismissible: true
			});
			console.log(error);
		}
	}
}

</script>

<style lang='scss' scoped>
@use '@/assets/scss/main.scss' as *;
.content-wrapper {
	margin-top: 5rem;
	margin-bottom: 6rem;
	padding: 2rem;
	color: #ffffff;
	background: $gradient;
	border-radius: 1rem;
	
	div:not(:last-child) {
		margin-bottom: 3rem;
	}

	.checkbox {
		font-size: 1.8rem;

		label {
			margin-left: 1rem;
			cursor: pointer;
		}
		input {
			cursor: pointer;
		}
	}

	p {
		max-width: 100%;
		font-size: 2rem;
		font-weight: 600;
	}

	.btn {
		margin-right: 1rem;
		margin-bottom: 1rem;
	}

}
</style>

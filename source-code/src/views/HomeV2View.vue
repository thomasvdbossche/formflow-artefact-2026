<template>
	<main :key="renderKey" ref="mainRef">
		<section>
			<h1>Add your own course or learning material</h1>
			<p>
				Share the information about your course or learning material here. We will review it as soon as possible
				and publish it online.
			</p>
			<p>
				💡 In the description you have plenty of room to explain your course: think about structure, and use
				headings & bullets. Try to answer these prompts: What will people learn? Why should you take this
				course? What are the benefits for your job? Who are the instructors? Dedicated fields for target group
				and location appear later in the form.
			</p>
			<p>
				Curious how your page will look? Example links to the published-course view and a
				provider's own page are omitted from this anonymous artefact.
			</p>
			<p>
				Contact information omitted for anonymous review.
			</p>
		</section>

		<section v-if="formStep === 0">
			<FormCallToActionComponent @handleSubmit="formStep = 1" :autofill="true"></FormCallToActionComponent>
		</section>

		<section v-show="formStep === 1">
			<h2>Content</h2>
			<InputFieldTextComponent id='title' label='Compelling, clear title about your course content' :suggestions="getOpenaiResponse?.title" :modelValue="formData.title.value" @update:modelValue="formData.title.value = $event; validator.validateField('title')" :error="formData.titleError.value" required :autofill="true"></InputFieldTextComponent>
			<InputFieldTextareaComponent id='introduction' label='Short introduction. Think what, who, why, and the benefits' :suggestions="getOpenaiResponse?.introduction" :modelValue="formData.introduction.value" @update:modelValue="formData.introduction.value = $event; validator.validateField('introduction')" :error="formData.introductionError.value" required :autofill="true"></InputFieldTextareaComponent>
			<InputFieldTextComponent id='subtitle' label='Subtitle (extra context with the title, e.g. "3 workshops")' :suggestions="getOpenaiResponse?.subtitle" :modelValue="formData.subtitle.value" @update:modelValue="formData.subtitle.value = $event; validator.validateField('subtitle')" :error="formData.subtitleError.value" required :autofill="true"></InputFieldTextComponent>
			<InputFieldRichTextComponent id='description' label='Description (use headings and bullets for more structure. Mention content, programme, why, benefits, instructors.)' :suggestions="getOpenaiResponse?.description" :modelValue="formData.description.value" @update:modelValue="formData.description.value = $event" :error="formData.descriptionError.value" :required="false" :autofill="true"></InputFieldRichTextComponent>
			<InputFieldTextComponent id='courseLink' label='Link to registration or more information' :suggestions="[]" :modelValue="formData.courseLink.value" @update:modelValue="formData.courseLink.value = $event; validator.validateField('courseLink')" :error="formData.courseLinkError.value" required></InputFieldTextComponent>
			<InputFieldRadioComponent id='courseType' label='Course type' :suggestions="getOpenaiResponse?.courseType" :modelValue="formData.courseType.value" @update:modelValue="formData.courseType.value = $event; validator.validateField('courseType')" :error="formData.courseTypeError.value" :options=courseTypeOptions required></InputFieldRadioComponent>
			
			<div v-if="formData.courseType.value === 'This course takes place on specific dates or over a set period.'">
				<div class='input-row'>
					<InputFieldTextComponent id='startDate' label='Start date' :suggestions="getOpenaiResponse?.startDate" :modelValue="formData.startDate.value" @update:modelValue="formData.startDate.value = $event; validator.validateField('startDate')" :error="formData.startDateError.value" type='date' required></InputFieldTextComponent>
					<InputFieldTextComponent id='endDate' label='End date' :suggestions="getOpenaiResponse?.endDate" :modelValue="formData.endDate.value" @update:modelValue="formData.endDate.value = $event; validator.validateField('endDate')" :error="formData.endDateError.value" type='date' required></InputFieldTextComponent>
				</div>
				<div class="input-row">
					<InputFieldTextComponent id='startTime' label='Start time' :suggestions="getOpenaiResponse?.startTime" :modelValue="formData.startTime.value" @update:modelValue="formData.startTime.value = $event; validator.validateField('startTime')" :error="formData.startTimeError.value" type='time' :required="false"></InputFieldTextComponent>
					<InputFieldTextComponent id='endTime' label='End time' :suggestions="getOpenaiResponse?.endTime" :modelValue="formData.endTime.value" @update:modelValue="formData.endTime.value = $event; validator.validateField('endTime')" :error="formData.endTimeError.value" type='time' :required="false"></InputFieldTextComponent>
				</div>
			</div>
		</section>

		<section v-show="formStep === 2">
			<h2>Categories & metadata</h2>
			<div class='input-row'>
				<InputFieldDropdownSelectComponenet id='organisers' label='Organiser(s)' :multiple=true  :options="organisersOptions" :modelValue="formData.organisers.value" @update:model-value="formData.organisers.value = $event; validator.validateField('organisers')" :error="formData.organisersError.value" required></InputFieldDropdownSelectComponenet>
				<InputFieldCheckboxComponent id='PrimaryTargetGroup' label='Primary target group' :modelValue="formData.PrimaryTargetGroup.value" @update:model-value="formData.PrimaryTargetGroup.value = $event; validator.validateField('PrimaryTargetGroup')" :options="PrimaryTargetGroupOptions" :error="formData.PrimaryTargetGroupError.value" required></InputFieldCheckboxComponent>
				<InputFieldTextComponent id='targetGroup' label='Target audience (who is this course for? Max. 125 characters)' :suggestions="getOpenaiResponse?.targetGroup" :modelValue="formData.targetGroup.value" @update:modelValue="formData.targetGroup.value = $event; validator.validateField('targetGroup')" :error="formData.targetGroupError.value" required :autofill="true"></InputFieldTextComponent>
				<InputFieldDropdownSelectComponenet id='knowledgeLevel' label='Knowledge level' :multiple=true :options="knowledgeLevelOptions" :modelValue="formData.knowledgeLevel.value" @update:model-value="formData.knowledgeLevel.value = $event; validator.validateField('knowledgeLevel')" :error="formData.knowledgeLevelError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldTextComponent id='requirements' label='Prerequisites / Requirements' :suggestions="getOpenaiResponse?.requirements" :modelValue="formData.requirements.value" @update:modelValue="formData.requirements.value = $event; validator.validateField('requirements')" :error="formData.requirementsError.value" required :autofill="true"></InputFieldTextComponent>
				
				<InputFieldDropdownSelectComponenet id='priceLevel' label='Price (range)' :multiple=false  :options="priceLevelOptions" :modelValue="formData.priceLevel.value" @update:model-value="formData.priceLevel.value = $event; validator.validateField('priceLevel')" :error="formData.priceLevelError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldTextComponent id='exactPrice' label='Price (exact)' :suggestions="getOpenaiResponse?.exactPrice" :modelValue="formData.exactPrice.value" @update:modelValue="formData.exactPrice.value = $event; validator.validateField('exactPrice')" :type="'number'" :error="formData.exactPriceError.value" required :autofill="true"></InputFieldTextComponent>
				
				<InputFieldDropdownSelectComponenet id='afterCourseGoals' label='After this course I want to' :multiple=true :options="afterCourseGoalsOptions" :modelValue="formData.afterCourseGoals.value" @update:model-value="formData.afterCourseGoals.value = $event; validator.validateField('afterCourseGoals')" :error="formData.afterCourseGoalsError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldDropdownSelectComponenet id='scopeOfApplication' label='Scope of application' :multiple=true :options="scopeOfApplicationOptions" :modelValue="formData.scopeOfApplication.value" @update:model-value="formData.scopeOfApplication.value = $event; validator.validateField('scopeOfApplication')" :error="formData.scopeOfApplicationError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldDropdownSelectComponenet id='ethicDomains' label='Ethical domain' :multiple=true :options="ethicDomainsOptions" :modelValue="formData.ethicDomains.value" @update:model-value="formData.ethicDomains.value = $event; validator.validateField('ethicDomains')" :error="formData.ethicDomainsError.value" :required="false" :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldDropdownSelectComponenet id='certificate' label='Certificate' :multiple=false :options="certificateOptions" :modelValue="formData.certificate.value" @update:model-value="formData.certificate.value = $event; validator.validateField('certificate')" :error="formData.certificateError.value" :required="false" :autofill="true"></InputFieldDropdownSelectComponenet>
				
				<InputFieldDropdownSelectComponenet id='language' label='Language' :multiple=false :options="languageOptions" :modelValue="formData.language.value" @update:model-value="formData.language.value = $event; validator.validateField('language')" :error="formData.languageError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldTextComponent id='totalHours' label='Total number of course hours' :suggestions="getOpenaiResponse?.totalHours" :modelValue="formData.totalHours.value" @update:model-value="formData.totalHours.value = $event; validator.validateField('totalHours')" :error="formData.totalHoursError.value" required :autofill="true"></InputFieldTextComponent>
				<InputFieldDropdownSelectComponenet id='locationZone' label='Region' :multiple=false :options="locationZoneOptions" :modelValue="formData.locationZone.value" @update:model-value="formData.locationZone.value = $event; validator.validateField('locationZone')" :error="formData.locationZoneError.value" required :autofill="true"></InputFieldDropdownSelectComponenet>
				<InputFieldTextComponent id='locationAddress' label='Where does the course take place?' :suggestions="getOpenaiResponse?.locationAddress" :modelValue="formData.locationAddress.value" @update:model-value="formData.locationAddress.value = $event; validator.validateField('locationAddress')" :error="formData.locationAddressError.value" required :autofill="true"></InputFieldTextComponent>
			</div>

			<div>
				<h2>Who can the platform contact with questions about this course? (not public)</h2>

				<div class="input-row no-clarity">
					<InputFieldTextComponent id='firstName' label='First name' :model-value="formData.firstName.value" @update:model-value="formData.firstName.value = $event; validator.validateField('firstName')" :error="formData.firstNameError.value" required></InputFieldTextComponent>
					<InputFieldTextComponent id='lastName' label='Last name' :model-value="formData.lastName.value" @update:model-value="formData.lastName.value = $event; validator.validateField('lastName')" :error="formData.lastNameError.value" required>"></InputFieldTextComponent>
					<InputFieldTextComponent id='email' label='Email address' :model-value="formData.email.value" @update:model-value="formData.email.value = $event; validator.validateField('email')" :error="formData.emailError.value" required></InputFieldTextComponent>
					<InputFieldTextComponent id='organisationName' label='Organisation' :model-value="formData.organisationName.value" @update:model-value="formData.organisationName.value = $event; validator.validateField('organisationName')" :error="formData.organisationNameError.value" required></InputFieldTextComponent>
				</div>
			</div>
		</section>

		<div class="section" v-if="formStep != 0">
			<button v-if="formStep > 1" @click="handleGoBack()" class="btn secondary">Previous step</button>
			<button ref="submitButton" @click="handleSubmit()" class="btn">Next step</button>
		</div>
	</main>

	<div>
		
	</div>
	<LoadingComponent v-if="loading"></loadingComponent>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue';
import { useOpenaiResponseStore } from '@/stores/openaiResponseStore';
import InputFieldTextComponent from '@/components/InputFieldTextComponent.vue';
import InputFieldTextareaComponent from '@/components/InputFieldTextareaComponent.vue';
import InputFieldRichTextComponent from '@/components/InputFieldRichTextComponent.vue';
import InputFieldRadioComponent from '@/components/InputFieldRadioComponent.vue';
import InputFieldCheckboxComponent from '@/components/InputFieldCheckboxComponent.vue';
import InputFieldDropdownSelectComponenet from '@/components/InputFieldDropdownSelectComponenet.vue';
import { resetFormData, useFormData, useFormValidator, type FieldName } from '@/utils';
import { afterCourseGoals, certificates, ethicDomains, knowledgeLevels, languages, locationZones, organisers, priceLevels, scopeOfApplications } from '@/utils/formData';
import FormCallToActionComponent from '@/components/formCallToActionComponent.vue';
import LoadingComponent from '@/components/LoadingComponent.vue';
import { storeToRefs } from 'pinia';
import { useToast } from 'vue-toast-notification';
import { storeInfto } from '@/firebase';

const toast = useToast();
const formData = useFormData();
let validator = useFormValidator(formData);

const formStep = ref<number>(0);
const renderKey = ref<number>(0);
const loading = ref<boolean>(false);
const mainRef = ref<HTMLElement | null>(null);
const submitButton = ref<HTMLButtonElement | null>(null);
const openaiResponseStore = useOpenaiResponseStore();
const { getOpenaiResponse } = storeToRefs(openaiResponseStore);


const courseTypeOptions = [{ label: "This course takes place on specific dates or over a set period.", value: "This course takes place on specific dates or over a set period." }, { label: "Participants can follow this course in their own time. This course has no fixed dates.", value: "Participants can follow this course in their own time. This course has no fixed dates." },]
const organisersOptions = [{ group_name: '', options: organisers }];
const PrimaryTargetGroupOptions = [{label: 'Research', value: 'Research'}, {label: 'Lifelong learning', value: 'Lifelong learning'}];

const priceLevelOptions = computed(() => getOpenaiResponse.value?.priceLevel ? [{ group_name: 'AI suggestions', options: getOpenaiResponse.value.priceLevel }, { group_name: '', options: priceLevels }]: [{ group_name: '', options: priceLevels }]);
const afterCourseGoalsOptions = computed(() => getOpenaiResponse.value?.afterCourseGoals ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.afterCourseGoals}, {group_name: '', options: afterCourseGoals}] : [{group_name: '', options: afterCourseGoals}]);
const ethicDomainsOptions = computed(() => getOpenaiResponse.value?.ethicDomains ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.ethicDomains}, {group_name: '', options: ethicDomains}] : [{group_name: '', options: ethicDomains}]);
const certificateOptions = computed(() => getOpenaiResponse.value?.certificate ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.certificate}, {group_name: '', options: certificates}] : [{group_name: '', options: certificates}]);
const knowledgeLevelOptions = computed(() => getOpenaiResponse.value?.knowledgeLevel ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.knowledgeLevel}, {group_name: '', options: knowledgeLevels}] : [{group_name: '', options: knowledgeLevels}]);
const scopeOfApplicationOptions =  computed(() => getOpenaiResponse.value?.scopeOfApplication ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.scopeOfApplication}, {group_name: '', options: scopeOfApplications}] : [{group_name: '', options: scopeOfApplications}]);
const languageOptions = computed(() => getOpenaiResponse.value?.language ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.language}, {group_name: '', options: languages}] : [{group_name: '', options: languages}]);
const locationZoneOptions = computed(() => getOpenaiResponse.value?.locationZone ? [{group_name: 'AI suggestions', options: getOpenaiResponse.value.locationZone}, {group_name: '', options: locationZones}] : [{group_name: '', options: locationZones}]);

const handleSubmit = async () => {
	validator = useFormValidator(formData);
	if (formStep.value === 1) {
		const { isValid, errors } = validator.validateFields(['title', 'introduction', 'subtitle', 'courseLink', 'courseType', 'startDate', 'endDate', 'startTime', 'endTime']);
		if (isValid) {
			formStep.value = 2;
			mainRef.value && mainRef.value.scrollIntoView();
			submitButton.value && (submitButton.value.innerText = 'Submit');
		}
		else {
			scrollToFirstError(errors);
		}

	}
	else {
		const { isValid, errors } = validator.validateFields(['organisers', 'PrimaryTargetGroup', 'requirements', 'priceLevel', 'afterCourseGoals', 'locationAddress', 'targetGroup', 'exactPrice', 'knowledgeLevel', 'scopeOfApplication', 'language', 'locationZone', 'totalHours', 'firstName', 'lastName', 'email', 'organisationName']);
		if (isValid) {
			
			formStep.value = 0;
			await storeInfto(formData);
			openaiResponseStore.clearOpenaiResponse();
			resetFormData(formData);
			renderKey.value++;
			toast.success('Thanks for filling out the form! We will review it as soon as possible and publish it online.', {
				duration: 10000,
				position: 'top'
			});

		}
		else {
			scrollToFirstError(errors);
		}
	}
}

const handleGoBack = () => {
	formStep.value = 1;
	submitButton.value && (submitButton.value.innerText = 'Next step');

}

const scrollToFirstError = (errorFields: FieldName[]): void => {
	if (errorFields.length > 0) {
		const firstErrorField = document.getElementById(errorFields[0])
		if (firstErrorField) {
			firstErrorField.scrollIntoView({ behavior: 'smooth', block: 'center' })
		}
	}
}

</script>



<style lang="scss" scoped>
@use '@/assets/scss/main.scss' as *;

@media screen and (min-width: 50rem) {
	.input-row {
		& > * {
			margin-top: 3rem;
		}
	}
	
}

h2 {
	margin-top: 6rem;
}

.btn {
	margin: 5rem auto;

	&:first-child {
		margin-right: 2rem;
	}
}

p {
	font-size: 2.2rem;
	line-height: 3rem;
}

</style>

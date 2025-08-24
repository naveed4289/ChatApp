<template>
  <div class="flex min-h-screen font-sans bg-slate-50">
    <!-- Left Form Section -->
    <div class="flex flex-col justify-center max-w-md w-full px-9 py-12 ml-12 md:ml-24">
      <!-- Logo -->
      <div class="flex items-center gap-3 mb-6">
        <div
          class="w-10 h-10 rounded-xl flex items-center justify-center bg-gradient-to-tr from-indigo-400 to-purple-600 shadow-lg"
        >
          <span class="text-white font-bold text-xl">W</span>
        </div>
        <h1
          class="text-2xl font-bold bg-gradient-to-tr from-indigo-400 to-purple-600 bg-clip-text text-transparent"
        >
          Whistle It.
        </h1>
      </div>

      <h2 class="text-2xl sm:text-3xl font-bold text-slate-800 mb-1">Create Account</h2>
      <p class="text-slate-500 mb-6">Fill the form below to create an account</p>

      <form @submit.prevent="handleRegister" class="flex flex-col gap-6" novalidate>
        <!-- First Name -->
        <div class="relative">
          <input
            v-model="firstName"
            type="text"
            autocomplete="off"
            spellcheck="false"
            placeholder=" "
            :class="[
              'peer w-full px-4 py-3 border-2 rounded-xl text-base bg-slate-50 placeholder-transparent transition focus:outline-none focus:ring-4',
              fieldTouched.firstName && errors.firstName
                ? 'border-red-500 focus:ring-red-200'
                : fieldTouched.firstName && !errors.firstName && firstName
                ? 'border-emerald-500 focus:ring-emerald-200'
                : 'border-gray-300 focus:border-indigo-400 focus:ring-indigo-200',
            ]"
            @focus="touchField('firstName')"
            @input="clearFieldError('firstName')"
          />
          <label
            class="absolute left-3 top-3 text-slate-400 bg-white px-1 transition-all peer-focus:-top-2 peer-focus:text-xs peer-focus:text-indigo-500 peer-not-placeholder-shown:-top-2 peer-not-placeholder-shown:text-xs peer-not-placeholder-shown:text-indigo-500 font-medium"
            >First Name*</label
          >

          <p
            v-if="fieldTouched.firstName && errors.firstName"
            class="mt-1 text-xs text-red-500 font-medium"
          >
            {{ errors.firstName }}
          </p>
        </div>

        <!-- Last Name -->
        <div class="relative">
          <input
            v-model="lastName"
            type="text"
            autocomplete="off"
            spellcheck="false"
            placeholder=" "
            :class="[
              'peer w-full px-4 py-3 border-2 rounded-xl text-base bg-slate-50 placeholder-transparent transition focus:outline-none focus:ring-4',
              fieldTouched.lastName && errors.lastName
                ? 'border-red-500 focus:ring-red-200'
                : fieldTouched.lastName && !errors.lastName && lastName
                ? 'border-emerald-500 focus:ring-emerald-200'
                : 'border-gray-300 focus:border-indigo-400 focus:ring-indigo-200',
            ]"
            @focus="touchField('lastName')"
            @input="clearFieldError('lastName')"
          />
          <label
            class="absolute left-3 top-3 text-slate-400 bg-white px-1 transition-all peer-focus:-top-2 peer-focus:text-xs peer-focus:text-indigo-500 peer-not-placeholder-shown:-top-2 peer-not-placeholder-shown:text-xs peer-not-placeholder-shown:text-indigo-500 font-medium"
            >Last Name*</label
          >

          <p
            v-if="fieldTouched.lastName && errors.lastName"
            class="mt-1 text-xs text-red-500 font-medium"
          >
            {{ errors.lastName }}
          </p>
        </div>

        <!-- Email -->
        <div class="relative">
          <input
            v-model="email"
            type="email"
            autocomplete="off"
            spellcheck="false"
            placeholder=" "
            :class="[
              'peer w-full px-4 py-3 border-2 rounded-xl text-base bg-slate-50 placeholder-transparent transition focus:outline-none focus:ring-4',
              fieldTouched.email && errors.email
                ? 'border-red-500 focus:ring-red-200'
                : fieldTouched.email && !errors.email && email
                ? 'border-emerald-500 focus:ring-emerald-200'
                : 'border-gray-300 focus:border-indigo-400 focus:ring-indigo-200',
            ]"
            @focus="touchField('email')"
            @input="clearFieldError('email')"
          />
          <label
            class="absolute left-3 top-3 text-slate-400 bg-white px-1 transition-all peer-focus:-top-2 peer-focus:text-xs peer-focus:text-indigo-500 peer-not-placeholder-shown:-top-2 peer-not-placeholder-shown:text-xs peer-not-placeholder-shown:text-indigo-500 font-medium"
            >Email Address*</label
          >

          <p
            v-if="fieldTouched.email && errors.email"
            class="mt-1 text-xs text-red-500 font-medium"
          >
            {{ errors.email }}
          </p>
        </div>

        <!-- Password -->
        <div class="relative">
          <!-- Input and Eye Button Container -->
          <div class="relative">
            <input
              v-model="password"
              :type="showPassword ? 'text' : 'password'"
              autocomplete="new-password"
              placeholder=" "
              class="peer w-full px-4 py-3 border-2 rounded-xl text-base bg-slate-50 placeholder-transparent transition focus:outline-none focus:ring-4 border-gray-300 focus:border-indigo-400 focus:ring-indigo-200"
              @focus="touchField('password')"
              @input="clearFieldError('password')"
            />

            <label
              class="absolute left-3 top-3 text-slate-400 bg-white px-1 transition-all peer-focus:-top-2 peer-focus:text-xs peer-focus:text-indigo-500 peer-not-placeholder-shown:-top-2 peer-not-placeholder-shown:text-xs peer-not-placeholder-shown:text-indigo-500 font-medium"
            >
              Password*
            </label>

            <!-- Eye toggle -->
            <button
              type="button"
              class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-indigo-500"
              @click="showPassword = !showPassword"
            >
              <span v-if="showPassword">🙈</span>
              <span v-else>👁️</span>
            </button>
          </div>

          <!-- Error message below input -->
          <p
            v-if="fieldTouched.password && errors.password"
            class="mt-1 text-xs text-red-500 font-medium"
          >
            {{ errors.password }}
          </p>
        </div>

        <!-- Terms -->
        <div
          class="flex items-start gap-2 rounded-lg"
          :class="{
            'bg-red-50 border border-red-200 p-2':
              fieldTouched.acceptTerms && errors.acceptTerms,
          }"
        >
          <input
            v-model="acceptTerms"
            type="checkbox"
            id="terms"
            class="w-5 h-5 mt-1 accent-indigo-500"
            @change="touchField('acceptTerms')"
          />
          <label for="terms" class="text-slate-500 text-sm">
            I accept the
            <a href="#" class="text-indigo-500 font-semibold hover:underline"
              >Terms of use</a
            >
            and
            <a href="#" class="text-indigo-500 font-semibold hover:underline"
              >Privacy Policy.</a
            >
          </label>
        </div>
        <p
          v-if="fieldTouched.acceptTerms && errors.acceptTerms"
          class="mt-1 text-xs text-red-500 font-medium ml-7 -mt-2"
        >
          {{ errors.acceptTerms }}
        </p>

        <!-- Submit -->
        <button
          type="submit"
          class="mt-2 px-6 py-3 rounded-xl text-white font-semibold text-base bg-gradient-to-tr from-indigo-400 to-purple-600 shadow-lg transition hover:-translate-y-1 hover:shadow-xl disabled:opacity-70 disabled:cursor-not-allowed"
          :disabled="isSubmitting"
        >
          <span v-if="isSubmitting">Creating Account...</span>
          <span v-else>Create Account</span>
        </button>
      </form>

      <!-- Already have an account -->
      <p class="text-sm text-slate-600 mt-6 text-center">
        Already have an account?
        <a href="#" class="text-indigo-500 font-semibold hover:underline">Sign In</a>
      </p>
    </div>

    <!-- Right Background -->
    <div
      class="flex-1 min-h-screen bg-[url('/src/assets/bganimation.svg')] bg-cover bg-center hidden md:block"
    ></div>
  </div>
</template>

<script>
export default {
  name: "SignupForm",
  data() {
    return {
      firstName: "",
      lastName: "",
      email: "",
      password: "",
      acceptTerms: false,
      showPassword: false,
      errors: {},
      fieldTouched: {},
      isSubmitting: false,
    };
  },
  methods: {
    touchField(field) {
      this.fieldTouched[field] = true;
      this.validateField(field);
    },
    clearFieldError(field) {
      if (this.errors[field]) delete this.errors[field];
      this.validateField(field);
    },
    validateField(field) {
      const e = { ...this.errors };

      if (field === "firstName") {
        !this.firstName.trim()
          ? (e.firstName = "First name is required")
          : delete e.firstName;
      }
      if (field === "lastName") {
        !this.lastName.trim()
          ? (e.lastName = "Last name is required")
          : delete e.lastName;
      }
      if (field === "email") {
        if (!this.email) e.email = "Email address is required";
        else if (!/\S+@\S+\.\S+/.test(this.email))
          e.email = "Enter a valid email address";
        else delete e.email;
      }
      if (field === "password") {
        const re = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{6,}$/;
        if (!this.password) e.password = "Password is required";
        else if (!re.test(this.password))
          e.password =
            "Password must be 6+ chars, include uppercase, lowercase, number & special character";
        else delete e.password;
      }
      if (field === "acceptTerms") {
        !this.acceptTerms
          ? (e.acceptTerms = "You must accept the terms to continue")
          : delete e.acceptTerms;
      }

      this.errors = e;
    },
    validateForm() {
      this.fieldTouched = {
        firstName: true,
        lastName: true,
        email: true,
        password: true,
        acceptTerms: true,
      };
      Object.keys(this.fieldTouched).forEach(this.validateField);
      return Object.keys(this.errors).length === 0;
    },
    async handleRegister() {
      if (!this.validateForm()) return;
      this.isSubmitting = true;
      try {
        await new Promise((r) => setTimeout(r, 1200)); // simulate API
        alert("Account created successfully!");
      } catch (err) {
        alert("Something went wrong. Please try again.");
      } finally {
        this.isSubmitting = false;
      }
    },
  },
};
</script>

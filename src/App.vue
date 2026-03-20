<script setup>
  import BaseButton from './components/BaseButton.vue';
  import BaseBadge from './components/BaseBadge.vue';
  import BaseAlert from './components/BaseAlert.vue';
  import BaseCard from './components/BaseCard.vue';
</script>

<template>
  <div class="min-h-screen bg-gray-100 font-sans text-gray-800 pb-5">
    <div class="space-y-12 bg-white py-8 shadow-md flex justify-center">
      <div>
        <p class="text-blue-600 font-medium">TAILWIND CSS + VUE.JS</p>
        <h1 class="text-2xl font-bold mt-2">UI Kit Page Listing</h1>
        <p class="text-gray-500 mt-2">This Page demonstrates reusable UI patterns including buttons, badges, alerts, form comtrols, cards and responsive layout sections</p>
      </div>
    </div>

    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md ">
        <h2 class="text-xl font-bold mb-1">1. Buttons</h2>
        <p class="text-gray-500">Reusable action styles for primary, secondary, outline, and disabled states.</p>
        <div class="flex flex-wrap gap-5 mt-4">
          <BaseButton variant="primary">Primary Button</BaseButton>
          <BaseButton variant="secondary">Secondary Button</BaseButton>
          <BaseButton variant="outline">Outline Button</BaseButton>
          <BaseButton variant="primary" disabled>Disabled Button</BaseButton>
        </div>
    </div>

    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md ">
        <h2 class="text-xl font-bold mb-1">2. Badges</h2>
        <p class="text-gray-500">Small reusable labels for category, state, or status indication.</p>
        <div class="flex flex-wrap gap-3 mt-4">
          <BaseBadge type="success" text="Success" />
          <BaseBadge type="warning" text="Warning" />
          <BaseBadge type="error" text="Error" />
          <BaseBadge type="neutral" text="Neutral" />
        </div>
    </div>

    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md ">
        <h2 class="text-xl font-bold mb-1">3. Alerts</h2>
        <p class="text-gray-500">Reusable feedback messages for success, warning, and error states.</p>
        <div class="space-y-4 mt-4">
          <BaseAlert type="success" title="Success Alert" message="Your profile has been updated successfully." />
          <BaseAlert type="warning" title="Warning Alert" message="Please review the form before submitting." />
          <BaseAlert type="error" title="Error Alert" message="Something went wrong. Please try again later." />
        </div>
    </div>
    
    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md ">
        <h2 class="text-xl font-bold mb-1">4. Form Controls</h2>
        <p class="text-gray-500">Consistent form patterns with labels, helper text, and validation style.</p>
        <div class=" mt-6 space-y-5">
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label class="block text-sm font-medium mb-2 text-gray-600">Full Name</label>
              <input type="text" placeholder="Enter your full name" class="w-full border border-gray-300 rounded-xl p-3 focus:ring-blue-500 focus:border-blue-500" />
              <p class="text-xs text-gray-400 mt-2">Use a clear and complete student name.</p>
            </div>
            <div>
              <label class="block text-sm font-medium mb-2 text-gray-600">Email Address</label>
              <input type="email" placeholder="Enter your email" class="w-full border border-gray-300 rounded-xl p-3 focus:ring-blue-500 focus:border-blue-500" />
              <p class="text-xs text-gray-400 mt-2">Example: student@mail.kmutt.ac.th</p>
            </div>
          </div>
          <div>
            <label class="block text-sm font-medium mb-2 text-gray-600">Role</label>
            <select class="w-full border text-gray-600 border-gray-300 rounded-xl p-3 focus:ring-blue-500 focus:border-blue-500">
              <option>Select your role</option>
            </select>
          </div>
          <div>
            <label class="block text-sm font-medium mb-2 text-gray-600">Message</label>
            <textarea rows="3" placeholder="Write your message here" class="w-full border border-gray-300 rounded-xl p-3 focus:ring-blue-500 focus:border-blue-500"></textarea>
            <p class="text-xs text-red-500 mt-2">This is an example of validation/helper text styling.</p>
          </div>
          <div class="mt-5">
            <BaseButton variant="primary">Submit Form</BaseButton>
          </div>
        </div>
    </div>
    
    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md ">
        <h2 class="text-xl font-bold mb-1">5. Cards</h2>
        <p class="text-gray-500">Responsive card layout for reusable content blocks such as event, profile, or product cards.</p>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-4">
          <BaseCard title="Basic Card" description="A simple reusable card for general content blocks in a dashboard or landing page." badgeText="New" badgeType="blue">
            <template #footer>
              <BaseButton variant="outline" class="w-28 shadow-xs text-center block !p-2 !rounded-lg !border-gray-300 !text-gray-800 hover:!bg-gray-100">View Details</BaseButton>
            </template>
          </BaseCard>
          <BaseCard title="Student Profile Card" description="A profile summary card showing student status, program, and quick information." badgeText="Profile" badgeType="blue">
            <template #footer>
              <BaseButton variant="outline" class="w-28 shadow-xs text-center block !p-2 !rounded-lg !border-gray-300 !text-gray-800 hover:!bg-gray-100">View Details</BaseButton>
            </template>
          </BaseCard>
          <BaseCard title="Event Card" description="A reusable event component for workshops, seminars, or hackathon activities." badgeText="Event" badgeType="blue">
            <template #footer>
              <BaseButton variant="outline" class="w-28 shadow-xs text-center block !p-2 !rounded-lg !border-gray-300 !text-gray-800 hover:!bg-gray-100">View Details</BaseButton>
            </template>
          </BaseCard>
        </div>
    </div>

    <div class="bg-white my-8 mx-120 p-8 rounded-xl shadow-md"> <h2 class="text-xl font-bold mb-1">6. Responsive Layout Example</h2>
        <p class="text-gray-500">A reusable section layout with content on the left and summary panel on the right.</p>
        
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-6">
            
            <div class="md:col-span-2  rounded-xl p-6 bg-gray-100">
                <h3 class="font-bold text-lg mb-2 text-gray-800">Main Content Area</h3>
                <p class="text-gray-500">This area can be used for dashboard content, a feature section, course details, or product descriptions.
                  It demonstrates a simple reusable container pattern with consistent padding, rounded corners, and spacing.</p>
            </div>

            <div class="border border-blue-100 rounded-xl p-6 bg-blue-600 flex flex-col justify-between">
                <div>
                    <h3 class="font-bold text-lg mb-2 text-white">Summary Panel</h3>
                    <p class="text-blue-100 text-sm mb-6">This panel can be reused for quick stats, announcements, or call-to-action content.</p>
                </div>
                <BaseButton variant="primary" class="w-29 !bg-white !text-blue-500 hover:!bg-blue-100">Learn More</BaseButton>
            </div>

        </div>
    </div>
  </div>
</template>
Template: [Product Hunt](https://docs.google.com/document/d/1yrU5F6Gxhkfma91wf_IbZfexw8_fahbGQLW3EvwdfQI/edit#heading=h.bopfwhctiie4)

# ResQ

## Intro & Goal

Our goal is to make a platform that helps people find a hospital bed in a specific location. The information on hospital bed availability will be collected from local volunteers and directly from the hospital staff.

## Who's it for?

- **Patient** - Those who are in need of a hospital bed for the self of someone else.
- **Volunteer** - Those who provide the information on hospital bed availability.
- **Hospital Staff** - Those who work in a hospital officially and provide information on hospital bed availability.

## Why build it?

During the time of the COVID-19 pandemic, it is very important for the patient to find the nearest hospital bed as fast as possible.

## What is it?

### Glossary

- **User** - Application users.
- **Role** - Application roles.
- **Location** - Zone or Thana to locate a hospital during the search.
- **Hospital** - Hospital information.
- **Bed** - Hospital bed with list of facilities.

### User Types

- **Visitors** - Non-registered users, visitors, Can not perform any action.
- **Users** - Registered users who can search for a hospital bed, vote, and comment.
- **Volunteers** - Registered users who can update the availability status of the hospital bed.
- **Staff** - Registered users who work in a hospital and officially confirm the availability.
- **Admin** - Admin user who has access to any perform any action.

### User

`[TBD]`

### Role

`[TBD]`

### Location

- Location belongs to a district and division.

### Hospital

- Hospital can be added/updated/removed by the admin.
- Hospital hs a list of facilities.
- Hospital belongs to a location.
- Hospital has many beds.
- Hospital can be searched by location, bed availability, and facilities.

### Bed

- Bed belongs to a hospital.
- Bed has availability status.
- Bed has list of facilities.

## Brainstormed Ideas

`[TBD]`

## Tech Notes

### Stack

- **Server** - Elixir
- **Backend** - Elixir, PhoenixFramework
- **Frontend** - Bulma
- **Database** - PostgreSQL